---
title: Calling a Visio add-in from the ShapeSheet
description: Read when a ShapeSheet cell (EventDrop, EventDblClick, Actions) must run add-in code in Visio - marker events, context string, QUEUEMARKEREVENT vs RUNADDONWARGS, redo, stencil drop vs copy.
---

# Calling a Visio add-in from the ShapeSheet

A cell cannot call a COM/VSTO add-in: `RUNADDON` needs a VSL/EXE add-on, `CALLTHIS` is VBA only. Instead the cell queues a marker event; the add-in handles `Application.MarkerEvent` and reads the context string. Reference: [MarkerEvent](https://learn.microsoft.com/en-us/office/vba/api/visio.application.markerevent), [QUEUEMARKEREVENT](https://learn.microsoft.com/en-us/office/client-developer/visio/queuemarkerevent-function).

## Two formulas, two context strings

| Formula in the cell | `ContextString` in the handler |
|---|---|
| `QUEUEMARKEREVENT("/myapp /cmd=Run")` | `/myapp /cmd=Run` |
| `RUNADDONWARGS("QueueMarkerEvent","/myapp /cmd=Run")` | `/doc=1 /page=1 /shape=Sheet.5 /shapeu=Sheet.5 /myapp /cmd=Run` |

- **Only the built-in add-on `QueueMarkerEvent` tells where the cell is.** The function sends the text unchanged; the handler then does not know the shape. The reference does not mention this difference; the prefix is described only for the add-on ([Visio 2002 article](https://learn.microsoft.com/en-us/previous-versions/office/developer/office-xp/aa140366(v=office.10))).
- `/doc` = index in `Application.Documents`, `/page` = index in `Document.Pages` (indexes, not IDs).
- Cell in a master: `/doc=1 /master=2 /shape=Sheet.5 /shapeu=Sheet.5 ...`; `/master` = index in `Document.Masters`, no `/page`. Happens e.g. on a double-click in the master edit window.
- `/shape` and `/shapeu` are always `Sheet.<ID>`, also for a shape with a name of its own. For a sub-shape of a group it is the sub-shape. Resolve: `page.Shapes.ItemFromID[id]` (finds nested shapes).
- With the function the formula can add the shape itself: `"/id="&ID()` arrived as `/id=5`. _Unverified:_ no ShapeSheet function gives the document.

## Handler

```csharp
// ThisAddIn_Startup
Application.MarkerEvent += OnMarkerEvent;

void OnMarkerEvent(Visio.Application app, int sequenceNum, string contextString)
{
    // Every add-in gets the marker events of all solutions: check for the own switch first.
    // Split at the own switch: text before it is the place written by Visio, text after it is yours.
}
```

## Gotchas

- Event cells (`EventDblClick`, `EventDrop`, `Actions.X.Action`) fire only when triggered, not when the formula is set. A User cell fires as soon as the formula is set, then on each real change of a cell it depends on; an instance inheriting it from the master does not fire on drop, paste, duplicate or file open: [visio-cell-change-events](visio-cell-change-events.md).
- `EventDrop` fires on dropping a master instance, on duplicating a shape and on `Page.Drop(shape)`. It **fires again on redo** of the drop (not on undo). `Application.IsUndoingOrRedoing` is `False` in the marker handler, so it is no guard: use the Redo guard below.
- Duplicate of several selected shapes (`DoCmd` 1024): one copy fires `EventDrop`, the others `EventMultiDrop` (3 shapes: 1 + 2). A command that must run for every copy needs the formula in both cells. Paste (Ctrl+V) of several shapes behaves the same way (all copies ran the command).
- F4 (Repeat) after Ctrl+D duplicates the newest copies again (same offset) and fires `EventDrop`/`EventMultiDrop` for them: a counter goes `-2`, `-3`, `-4`. F4 after Ctrl+V pastes the clipboard again: same values as the first paste.
- Only the dropped shape fires: `EventDrop` of the sub-shapes of a group does not fire when the group is duplicated or dropped as a master instance, also not when the handler then ungroups it.
- Changes the handler makes for `EventDrop` join the Undo step of the drop: one Undo removes the shape. After Redo **the handler's change is there twice** (redo fires `EventDrop` again): a handler that counts `K1` up to `K2` on drop leaves `K3` after Undo + Redo. Seen with the handler's change inside `BeginUndoScope`/`EndUndoScope`.
- A handler that deletes or ungroups the dropped shape: Redo brings the handler's result back, then fires `EventDrop` for a `/shape` that no longer exists. `ItemFromID` throws (`An exception occurred.`); the Redo guard below avoids it.
- A handler change for `EventDblClick` inside one undo scope is one Undo step of its own. A scope without changes adds no Undo step, so the handler can open a scope for every command, also read-only ones.
- Cell values joined into the formula arrive as text in the UI locale, with unit: `"/w="&Width` gave `/w=25,4MM`, `"/n="&(1/3)` gave `/n=0,33333333333333` (German Windows). Pass the cell name and read the cell in the add-in.
- `""` in the formula gives `"` in the context string: `"/label=""two words"""` arrives as `/label="two words"`.
- No listener (add-in not loaded): nothing happens, no error, no cost.
- **A listener makes every queued marker cost Visio time inside the action, outside the handler.** Paste of 1,000 master instances whose `EventDrop`/`EventMultiDrop` call `RUNADDONWARGS("QueueMarkerEvent",...)`, 20-page drawing with 4,001 shapes, all pages loaded (Visio 2019 C2R x64, 2026-11): the `Paste` call took 15.3-15.5 s with a marker listener vs 7.7 s without; same with interop `Application.MarkerEvent +=` and with `EventList.AddAdvise(0x1100)`. The handler itself took 0.1-0.5 s for all 1,000; the markers arrived in one burst at the end of the paste. So ~8 ms per copied shape is Visio's: a marker in `EventDrop` is costly for mass copies. An empty document `ShapeAdded` handler cost ~1 s per 1,000 in the same test (single runs). A marker listener without any `VisioIsIdle` handler cost less (+2 s instead of +8 s, one run; _unverified_).
- **One marker queued from code early in a mass action slows the rest of it too.** Same drawing, VSTO add-in with a document `ShapeAdded` handler, paste of 1,000 instances (no marker cells): `Application.QueueMarkerEvent` once at the first `ShapeAdded` -> `Paste` 14.6-15.1 s (handlers 6.9-7.2 s); not queued 9.7-10.1 s (4.4-4.7 s); queued in `Application.ExitScope` of the action 11.3-11.7 s (4.4-4.7 s; the marker's own work ~0.1 s). Collect in the handler, queue one marker at `ExitScope`; it still runs in the action's Undo step ([visio-cell-change-events](visio-cell-change-events.md), Writes in the handler and Undo).

## Redo guard

On Redo of a drop, the document's `ShapeAdded` fires first, with `IsUndoingOrRedoing` `True`; the marker of `EventDrop` comes after the Redo and before the next `VisioIsIdle`. So: remember shapes added during Undo/Redo, skip markers from them, forget them at idle.

```csharp
// Document ShapeAdded (EventList.AddAdvise 0x8040 or EDocument_Event.ShapeAdded); top-level shapes only.
if (app.IsUndoingOrRedoing)
    redone.Add((shape.ContainingPageID, shape.ID));

// MarkerEvent, after parsing /doc /page /shape (indexes -> IDs):
if (redone.Contains((doc.Pages[pageIndex].ID, shapeId)))
    return; // Visio has brought the command's result back already

// VisioIsIdle
redone.Clear();
```

Verified: drop / duplicate, Undo, Redo (twice) leaves `K2` (not `K3`); duplicate of the redone shape in the same idle round still runs (`K3`); a handler that ungroups the dropped group: Redo without error.

One idle round covers the whole copy: on `Shape.Duplicate()` the document's `ShapeAdded`, the `EventDrop` marker and the `CellChanged` events of the cells the marker command writes all come before the next `VisioIsIdle` (in-process add-in, document `EventList`, out-of-process script with `Visio.InvisibleApp`; Visio 2019 build 20527, 2026-11-16). So what a handler remembers in `ShapeAdded` until idle (e.g. a value of the copy before the handler changed it) is still there when the marker command renames the copy, and the handler can decide again from it.

## Stencil drop or copy

`EventDrop` cannot tell a drop from a stencil from a paste or duplicate. The document's `ShapeAdded` can: `Application.CurrentScope` there is the command that adds the shape. Remember the shapes added by a drop the same way as the redo guard, e.g. to skip a counter that would only count up from the master's value.

| Action | `CurrentScope` in `ShapeAdded` |
|---|---|
| Drag from a stencil (mouse), `Page.Drop(master)`, `Page.Drop(shape)` | 1246 `Drop On Page` |
| Ctrl+V | 1022 `Paste` |
| Ctrl+D, `DoCmd(1024)`; F4 after Ctrl+D (1024 inside 1019 `Repeat`) | 1024 `Duplicate` |
| Ctrl+drag (mouse) | 1184 `Duplicate` |
| `Shape.Duplicate()` | 1166 `Duplicate` |
| Redo (`IsUndoingOrRedoing` `True`) | 1018 `Redo` |

```csharp
// Document ShapeAdded, top-level shapes; not during Undo/Redo
if (!app.IsUndoingOrRedoing && app.CurrentScope == 1246)
    dropped.Add((shape.ContainingPageID, shape.ID));   // clear at VisioIsIdle
```

Measured with `Application.EnterScope`/`ExitScope` and `ShapeAdded` handlers in a VSTO add-in, real mouse and keys (Visio Pro 2019 C2R x64, 2026-11). A counter in `EventDrop` guarded so: stencil drop by mouse keeps the master's value; Ctrl+V, Ctrl+D, F4 count up; Undo/Redo keep the values. _Unverified:_ drag of shapes between two drawing windows, Paste Special, other Visio versions (IDs are `visCmd*` command IDs).

## Test without the UI

- COM automation is enough: `Visio.InvisibleApp`, set the formula, then `cell.Trigger()` for event cells or `page.Drop(master, x, y)` for `EventDrop`. A VSTO add-in registered in HKCU loads in the invisible instance too.
- `cell.Trigger()` of an `Actions.X.Action` cell sets `Document.Saved` to False by itself, also when the handler changes nothing (seen with a marker no add-in handles); a click on the action in the shape's context menu does the same (a read-only command from a ribbon button does not). To check that a command writes nothing, do not test `Saved` after `Trigger`; call the add-in function another way, or compare cells.
- To log marker events from outside: `app.EventList.AddAdvise(0x1100, sink, "", "")` (`visEvtApp + visEvtMarker`) with a `[ComVisible(true)]` class that has `object VisEventProc(short code, object source, int id, int seqNum, object subject, object moreInfo)`. Read the text with `app.EventInfo[0]`; `EventInfo[seqNum]` failed for some events.
- A modal dialog opened by the handler (message box) or by Visio blocks the test: the automation call does not return until it is closed. Close it from a second process: enumerate the visible top-level windows of the Visio process (an invisible instance has no others), then `PostMessage(dialog, WM_COMMAND, GetDlgCtrlID(button), button)` with the first child of class `Button`.
  - Text of a message box (`#32770`): caption = `GetWindowText(dialog)`, message = `GetWindowText` of its children of class `Static` (the icon is a `Static` too, with empty text). Works from the second process; verified with WinForms `MessageBox.Show` in a VSTO add-in.
  - `cell.Trigger()` of an action whose marker command opens a modal WinForms dialog may return only after the dialog closed (the marker event can run inside the call; Visio 2019, 2026-12). It is a race: in one script run the first `Trigger()` returned at once and the second, on the same shape, blocked until the dialog closed (2026-12-19). To drive the dialog from the same script, trigger from a second STA thread with its own proxy (PowerShell: `[powershell]::Create()` with an STA runspace, `[Runtime.InteropServices.Marshal]::GetActiveObject('Visio.Application')`, compare `WindowHandle32` with the test's instance), work the dialog by window messages, then `EndInvoke`.
- `Application.ProcessID` is not the Windows process ID (seen: 747 for process 14740, 2773 for 16500). Take it from the window: `GetWindowThreadProcessId(Application.WindowHandle32)`; comparing `Get-Process VISIO` before and after the start may catch a Visio the user opens meanwhile.
- Run it on an STA thread that pumps messages (`Application.DoEvents()` in a wait loop). C# compiled with `Add-Type` on its own STA thread works; a version in plain PowerShell hung.

Verified with Visio Pro 2019 C2R x64 on German Windows (2026-10; Redo guard and `EventMultiDrop` 2026-11, VSTO add-in, actions by COM).
