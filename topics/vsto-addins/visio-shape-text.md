---
title: Visio shape text - typing into groups, line breaks, fields, text events, TEXTHEIGHT, tabs, symbols
description: Read when a Visio group's own text must take the user's typing, code reads or writes shape text (line breaks, fields), reacts to text changes, fits a shape to its text, or shows symbol characters.
---

# Visio shape text

Measured 2026-12-18, Visio 2019 C2R x64 build 20625, English UI, Windows 11; visible Visio driven by COM from PowerShell, real mouse and keys (`mouse_event`, `keybd_event`) for the UI parts.

## A group whose own text is the editable body

Group with its own geometry (frame) and own text, one member (a header band whose size and position are formulas of the group: `Width = Sheet.<g>!Width`, `PinY = Sheet.<g>!Height-2.5 mm`), group `SelectMode = 0` (group only), `IsTextEditTarget = TRUE` (default), `EventDblClick` empty (default), `DisplayMode = 1` (group behind members).

- A click on the member or the body selects the group.
- Typing with the group selected replaces the **group's** text, never the member's.
- A double click on the body **or on the member** opens the group's text for editing (member `LockTextEdit` 0 or 1 alike). So the member's text is never edited by the user.
- Group text block below the band: `TxtWidth = Width`, `TxtHeight = Height-5 mm`, `TxtPinY = (Height-5 mm)*0.5`, `TxtLocPinX/Y = TxtWidth*0.5 / TxtHeight*0.5`, `VerticalAlign = 0`.
- `Shape.Resize(dir, dist, visMillimeters)` (the COM twin of a selection handle) changes only the group's `Width`/`Height`/`Pin`; member formulas stay. A real-mouse handle drag: _unverified_.
- Ribbon formatting of such a group and how to keep the band out of it: [visio-format-protection](visio-format-protection.md).
- Group made by code: `Window.Select` both shapes, `Selection.Group()`; a group may keep one member after the other is deleted.

## Text by COM and by typing

| Input | Stored as |
|---|---|
| Enter (typed) | `U+000A` (still one `Para` row) |
| Shift+Enter (typed) | `U+2028` |
| `"a`r`nb"`, `"a`rb"` written by COM | kept as written (`U+000D U+000A`, `U+000D`) |
| `U+000B` written by COM | dropped |
| emoji (surrogate pair) | kept, counts 2 in `CharCount` |

- `Shape.Text = "..."` replacing a whole text gives the new text the format of the old text's first character: one `Char` row, `Char.Size` 12 pt kept (Visio 2019, 2026-12-19).
- A field (`Characters.AddCustomFieldU("PAGENAME()", 0)`): `Shape.Text` holds `U+FFFC` in its place; `Characters.Text` returns the field's current value (as `TextAsString`).
- Gotcha: `c.Begin = c.CharCount; c.End = c.CharCount` - the second `CharCount` is the range's (now 0), so `End = 0` and the range goes back to the start. Read the count once first.
- `Characters.CharProps(i)` is a parameterized property; from PowerShell set it by `[System.__ComObject].InvokeMember('CharProps', [Reflection.BindingFlags]::SetProperty, $null, $c, @([int16]2, [int16]1))` (`visCharacterStyle`, bold). Font: index 0 with `Document.Fonts.Item("<name>").ID` (`ItemU` does not exist there).
- Typed text goes through AutoCorrect: a line's first letter was capitalized (`cd` -> `Cd`).

## Text change events

Document `EventList.AddAdvise` (sink `IVisEventProc`):

- `TextChanged` = `0x2080` (`visEvtMod` + `visEvtText`), subject the `Shape`: **once per text edit** when typing (sequence `BeforeTextEdit` 0x323, `TextChanged`, `ExitTextEdit` 0x324 at the end, not per key); once per COM `Text =`; twice for `AddCustomFieldU`; once when a field's **value** changes (page rename under `PAGENAME()`, together with `CellChanged` of `Fields.Value`).
- Bullets (`Para.Bullet`) or character formats (`CharProps`) fire no `TextChanged`, only `CellChanged` of `Para.*` / `Char.*` (a format on part of the text adds `Char` rows and fires many cells).

## Fit the height to the text

- `TEXTHEIGHT(TheText, TxtWidth)` includes the top and bottom margin: 9 pt Calibri, margins 1.5 mm: 1 line 6.81 mm, 3 lines 14.43 mm, 10 lines 41.10 mm (3.81 mm per line).
- Height on a grid with a fixed band above the text block: `CEILING((TEXTHEIGHT(TheText,TxtWidth)+5 mm)/2.5 mm)*2.5 mm`. To keep the top edge, set `PinY` = old top - new height / 2 in the same step.
- Without fitting, text longer than the block runs out below the shape and over other shapes.

## Tab stops by code

- `AddSection(visSectionTab)` gives one row of type `visTagTab0` (136) with a single cell `Tabs.X1`; `AddRow(visSectionTab, 0, visTagTab2)` throws `Operation not allowed for this row type.`
- Set the row type instead: `Shape.RowType(visSectionTab, 0) = visTagTab2` (150) -> 7 cells `Tabs.X1` (count), `Tabs.Y1` (position stop 1), `Tabs.A1` (alignment, 2 = right), `Tabs.B1`, `Tabs.C1`, `Tabs.D1`, `Tabs.E1` (stop 2).
- A right tab at the right text edge that follows resizing: `Tabs.X1 = 1`, `Tabs.Y1 = Width-LeftMargin-RightMargin`, `Tabs.A1 = 2`; text `"Title\t<sign>"` puts the sign at the right edge.

## Symbol characters in shape text

32 candidates (light bulb, high voltage, warning sign, wrench, hammer, pencil, memo, `?` variants, package, lock, info, check, ballot box, euro, envelope, star, no entry, handshake, pushpin, speech balloon, label, bust, gear; with and without `U+FE0E`/`U+FE0F`) in three fonts on a dark band with white text and a light band with black text; outputs screen, `ExportAsFixedFormat` PDF, `Page.Export` PNG, `Document.PrintOut` to `Microsoft Print to PDF`: **all four looked alike**.

- `Char.Font` = **Segoe UI Symbol**: every candidate monochrome, **in the text color**. Weak there: `U+2139` (tiny i), `U+1F3F7` (tiny label), `U+1F91D` (odd handshake).
- Theme font (Calibri, characters it lacks come by fallback): emoji code points as **color emoji** (ignore the text color); BMP signs (`U+26A0`, `U+2692`, `U+2714`, `U+2610`, `U+20AC`, `U+2605` ...) and `U+FE0E` variants monochrome in the text color.
- Segoe UI Emoji: color, `U+FE0E` ignored.
- So for signs that must follow the text color: set the run (or the whole text) to Segoe UI Symbol. A mixed text (symbol runs in Segoe UI Symbol, rest theme font) renders fine.
- `Document.PrintOut(0, 1, 1, $false, 'Microsoft Print to PDF', $true, '<path>.pdf')` writes the PDF without a dialog (page tiled onto A4 sheets).
- Windows 10 rendering: _unverified_.
