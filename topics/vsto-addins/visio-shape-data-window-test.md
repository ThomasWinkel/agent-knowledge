---
title: Editing a value in Visio's Shape Data window from a test script
description: "Read when a test must type into Visio's anchored Shape Data window like a user (not by COM), e.g. to check what a user edit does to SETATREF or GUARD cells - window messages, no focus needed."
---

# Editing a value in Visio's Shape Data window from a test script

A COM write (`Cell.FormulaU`) is not the same code path as a user edit. To test the user path, drive the anchored Shape Data window. Measured with Visio 2019 C2R x64 (2026-10).

- Show it by COM: `$app.ActiveWindow.Windows.ItemFromID(1658).Visible = $true` (`visWinIDCustProp`); select the shape first. With nothing selected (`DeselectAll`) it shows the page's Shape Data: pane name `Shape Data - ThePage` (2026-10-31).
- UI Automation sees only a pane named `Shape Data - <shape name>` with a `ListBox` child (owner-drawn, no item elements). Take its `NativeWindowHandle`.
- One list item per visible row (`Prop.<row>.Invisible` false), **sorted by `SortKey` as text** (`"07"` < `"09"` < `"50"`), equal keys in section order; rows without a key: not verified (seen 2026-11-14, Visio 2019 build 20527). Compute the item index the same way, not by section order. `LB_GETCOUNT` (0x018B) gives the count, `LB_GETITEMRECT` (0x0198) the item rectangle.
- A click on the value part (right half of the item) opens an in-place editor: a new visible `RichEdit20W` child of the Visio main window (`VISIOA`).
- An item below the list's visible part: `LB_GETITEMRECT` gives a rectangle outside the client area, and a click there opens no editor. Scroll first: `LB_SETTOPINDEX` (0x0197, wParam = item index), wait ~300 ms, then read the rectangle (list 315x216 px, item 8: y 224-252 before, 84-112 after; Visio 2019 build 20625, 2026-12-02).
- Set its text with `WM_SETTEXT` and post `WM_KEYDOWN`/`WM_KEYUP` with `VK_RETURN`: Visio commits the value as a user edit, one Undo step.

Use window messages, not `SetForegroundWindow` + `SendKeys` or `mouse_event`: from a background process Windows usually refuses to bring Visio to the front, and the keystrokes go to the window that has the focus.

```powershell
$lp = [IntPtr](($y -shl 16) -bor $x)                         # client coords inside the item
[Win]::PostMessage($listBox, 0x0201, [IntPtr]1, $lp)         # WM_LBUTTONDOWN
[Win]::PostMessage($listBox, 0x0202, [IntPtr]0, $lp)         # WM_LBUTTONUP
Start-Sleep -Milliseconds 600                                # editor appears
[Win]::SendText($editor, 0x000C, [IntPtr]::Zero, "10A")      # WM_SETTEXT (SendMessageW, string lParam)
[Win]::PostMessage($editor, 0x0100, [IntPtr]0x0D, [IntPtr]0x001C0001)   # WM_KEYDOWN Enter
[Win]::PostMessage($editor, 0x0101, [IntPtr]0x0D, [IntPtr]0xC01C0001)   # WM_KEYUP Enter
```

- The editor stays open after the click until Enter; a second click script finds no *new* editor, so look for the visible `RichEdit20W` too.
- Fixed list row (`Type = 1`): the click opens a `REComboBox20W` (`CBS_DROPDOWNLIST`) as child of the Shape Data list box, not a `RichEdit20W`. Choose by `CB_SETCURSEL` (0x014E, wParam = item index), then post Enter to the combo; `WM_SETTEXT` does nothing. Items: `CB_GETCOUNT` (0x0146), `CB_GETLBTEXT` (0x0148). Also variable lists (`Type = 4`) and Boolean rows (`Type = 3`, items `FALSE`, `TRUE` in an English UI); item texts readable with `CB_GETLBTEXTLEN` (0x0149) + `CB_GETLBTEXT`.
- Editors of earlier edits stay as visible child windows: take the editor that appeared after the click (child list before vs. after), and post Esc only to it. Seen after an Esc posted to all editor windows: the window showed the page's Shape Data (selection gone), so the next click edited a page field. What the choice writes: [visio-cell-values](visio-cell-values.md#fixed-list-chosen-by-the-user).
- Enter commits and moves the in-place editor to the next row (a new combo for a list row, showing that row's value): close it with Esc (`VK_ESCAPE` 0x1B) before the next click.
- Close every in-place editor before a COM `Document.SaveAs`: with the combo of a list row still open after its Enter, `SaveAs` crashed Visio 2019 build 20625 (`VISLIB.dll`, 0xc0000005, same offset each time). Esc first saved in 2 of 2 runs, but in a longer script Esc to every editor window left 2 combos (one child of the list box, one of an `Afx:` window) and `SaveAs` crashed again (2 of 2). Hiding the Shape Data window first (`Visible = $false`) saved in 5 of 5 runs (2026-12-02).
- Hidden by COM, the window comes back in a later session (`Visible = $true`) behind the tab of the anchored window it is merged with (`Size & Position`, same `MergeID`): UI Automation then finds only a list box named `Size & Position - <shape name>`. `ItemFromID(1658).Activate()` brings its tab to the front. Then activate the drawing window again (`$app.ActiveWindow` saved before, `.Activate()`): with the Shape Data window active, a click on a text row opened no editor (3 of 3 tries; 2026-12-02).
- Verified: a text row and a number row (`7` -> `7`), each edit one Undo step; fixed list rows on a shape and on the page.
