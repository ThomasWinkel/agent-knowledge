---
title: Visio cell change events - marker cell vs filtered CellChanged, Undo
description: "Read when a Visio add-in must react to changed cells, shapes, pages or opened documents (drop, paste, delete, Undo), writes cells in a handler, follows added/deleted rows, or batches work per user action."
---

# Visio cell change events

Two ways to learn that a cell changed: a marker cell in every shape (`DEPENDSON` + `QUEUEMARKEREVENT`), or the `CellChanged` event with a Visio-side filter. Measured 2026-10-26, Visio 2019 C2R x64, out of process (C#, events on `Application`, own `Visio.InvisibleApp`), actions by COM: counts and Undo behavior are valid, times are not in-process times. UI actions checked by hand with a visible Visio (see UI below).

## What fires

| Action | marker cell `RUNADDONWARGS("QueueMarkerEvent","/x")+DEPENDSON(Prop.Name,Prop.Unit)` | `CellChanged`, filter on the Prop section | `ShapeAdded` / `BeforeShapeDelete` |
|---|---|---|---|
| Name set to a new value | 1 | 1 | - |
| Name set to the same value | 0 | 0 (no event at all) | - |
| other Prop cell changed | 0 | 1 | - |
| Undo / Redo of a name change | 1-2 / 1 | 1 / 1 | - |
| drop 1, `DropMany` 1,000, paste 1/100, duplicate | 0 | 0 | 1 per shape |
| delete 100 / its Undo | 0 | 0 | 100 / 100 |
| move 1,000 shapes (`Selection.Move`) | 0 | 0 (unfiltered: 1,000) | - |
| Redo of `DropMany` 1,000 + 50 name changes | 50 | 50 (unfiltered: 2,050) | 1,000 |
| open the document | 0 | 0 | 0 |
| page rename | 0 | 0 | `PageChanged` 1 |

- The marker cell fires only on a real change of a cell it depends on; a new instance (drop, paste, duplicate) or opening the file does not make it fire.
- The marker arrives after `ExitScope` of the action. `IsUndoingOrRedoing` is `false` in the marker handler, also on Undo: it cannot tell Undo from a user change.
- In the `CellChanged` handler `IsUndoingOrRedoing` is `true` on Undo/Redo. It needs no formula in the shapes, so it also covers shapes without master or built by the user.
- A handler that writes the watched cell (e.g. `Prop.Name`) triggers itself once more: guard it.
- Page order: `PageChanged` (`EventList.AddAdvise(visEvtPage + visEvtMod)`) fires for a rename and for `Background` on/off, but **not** when a page moves (`Page.Index = n` by COM; Visio 2019, in-process add-in, 2026-11). Reordering in the UI: not measured. To follow the order, compare the page IDs (`Pages[i].ID`) once Visio has been idle for a moment (e.g. a WinForms `Timer` of 500 ms restarted on every `VisioIsIdle`), not on every idle event.

## UI actions

- Shape Data window with 50 shapes selected, one field changed: one Undo step `Shape Data`; 50 filtered `CellChanged`, 50 markers. One Ctrl+Z / Ctrl+Y takes back / brings back all 50 changes together with the handler's writes; `IsUndoingOrRedoing` true in every `CellChanged` call.
- Ctrl+C/Ctrl+V of 50: `ShapeAdded` 50, nothing else. Delete 50: `BeforeShapeDelete` 50. Dragging 100 shapes: unfiltered `CellChanged` 208, filtered 0.
- Multiple selection shows only Shape Data rows with a `Label` ("No common data fields" otherwise). Rows of the shapes are matched by `Label` only (measured Visio 2019 build 20625, 2026-11, instances of different masters, value typed by window messages): `Prop.P1` and `Prop.P2` both labeled `Same` give one field, a typed value goes into both; `Prop.Q` labeled `L1` and `L2` gives no common field. Row order, `SortKey` and a hidden extra row in one shape do not matter. Each shape keeps its own row formula: `Prop.N = SETATREF(User.N.Prompt)` in one shape and `SETATREF(User.N)` in another, one typed value lands in the Prompt resp. the value cell.
- Editing the master (3 Prop labels): filtered `CellChanged` for every instance (303 with 100 instances).

## Filter CellChanged in Visio

`SetFilterSRC` takes **7 values per range**: section, row, cell of the start, section, row, cell of the end, then `-1` (True = listen) or `0` (exclude). Six values throw `An exception occurred.` ([reference](https://learn.microsoft.com/en-us/office/vba/api/visio.event.setfiltersrc)).

```csharp
const short visEvtCellChanged = 0x800 | 0x2000;               // visEvtCell + visEvtMod
var ev = app.EventList.AddAdvise(visEvtCellChanged, new Sink(), "", "");
Array src = new short[] { 243, 0, 0, 243, 32767, 32767, -1 };   // whole Prop section (visSectionProp)
ev.SetFilterSRC(ref src);

[ComVisible(true)]
public class Sink : Visio.IVisEventProc   // public, also its outer class; else AddAdvise throws
{
    public object VisEventProc(short code, object source, int id, int seq, object subject, object more)
    {
        var cell = (Visio.Cell)subject;    // cell.Name e.g. "Prop.Name", cell.Shape
        return null;
    }
}
```

## Handlers in process

Measured 2026-10-28/29, Visio 2019 C2R x64, VSTO add-in (Debug), actions by COM, drawing with 20,000 top-level shapes.

- **Do not handle `DocumentOpened`.** Any handler of it (interop event `Application.DocumentOpened` or `Application.EventList.AddAdvise` code `0x0002`; also `DocumentAdded` `0x8002`) makes every cell read and write 5-6 times slower for the whole session, whatever the handler does: reading ~25 cells of 6,500 shapes 36-39 s instead of 6-7 s. `DocumentCreated` (`0x0001`) and `BeforeDocumentClose` (`0x4002`) cost nothing, nor do document-level handlers incl. a filtered `CellChanged`. To give opened documents handlers, check `Application.Documents.Count` in `VisioIsIdle` (count changed, or a `BeforeDocumentClose` came) and attach the new ones.

- The interop's `Document` has no `BeforeShapeDelete` or `ConnectionsAdded`/`Deleted` events; advise them on the document: `doc.EventList.AddAdvise((short)(0x40 | 0x4000), sink, "", "")` (`visEvtShape` + `visEvtDel`, same `IVisEventProc` sink as above, `subject` is the `Shape`). `ShapeAdded` exists as a `Document` event (cast to `EDocument_Event`).
- One sink for all document events works: codes are object + action (`visEvtShape` 0x40, `visEvtPage` 0x10, `visEvtConnect` 0x100, `visEvtCell` 0x800; `visEvtAdd` 0x8000, `visEvtDel` 0x4000, `visEvtMod` 0x2000). Seen firing on the document's `EventList`: `ShapeAdded` `unchecked((short)0x8040)`, `BeforeShapeDelete` 0x4040, `BeforePageDelete` 0x4010, `ConnectionsAdded` `unchecked((short)0x8100)` and `ConnectionsDeleted` 0x4100 (`subject` = `Connects`), `CellChanged` 0x2800. `PageAdded` 0x8010 advised, firing not checked.
- Deleting a page fires no `BeforeShapeDelete` for its shapes (document event list); use `BeforePageDelete`.
- `Page.Duplicate` (and its Redo): `PageAdded` 0x8010 (the page holds its shapes already), then `ShapeAdded` per shape. Undo of a page delete: `PageAdded` only, no `ShapeAdded`. Undo of a duplicate and Redo of a delete: `BeforePageDelete` only.
- Events of cells your code writes come **after your code has returned**, in an event handler and in a `MarkerEvent` handler alike, so a "busy" flag set meanwhile never sees them; let them pass your filters (52,000 such `CellChanged` cost 9-11 s to deliver). Setting the `Event`'s `Enabled = 0` while writing does not stop them.
- Event delivery is cheap: 1,000 `ShapeAdded` or `BeforeShapeDelete` cost the empty handler 1 ms, 26,000 `CellChanged` 46-195 ms.
- **COM calls inside the handler, during the user's action, are slow: about 0.2-0.4 ms each** (normally about 10 us). Reading ~25 cells of each new shape in `ShapeAdded`: 3.5-5.3 s per 1,000 pasted shapes; the same reads after the action (at `ExitScope`): 0.4-0.5 s. Collect IDs in the handler (`ContainingPageID`, `ID`), read later. But a write after the action is an Undo step of its own (below).
  - Whole per-shape handler work (scan of the shape's rows + link writes, VSTO add-in, Visio 2019 C2R x64, 2026-11, actions by COM, per 1,000 shapes): in `ShapeAdded` paste 4.5 s, `DropMany` 4.8 s, Undo of a delete 3.4 s; deferred to after the action 1.2-1.4 s, 1.1-1.5 s, 0.7 s. Only `ShapeAdded` fired during these actions, so nothing else waited for the deferred work. To keep every other handler's view the same, do the pending work first at the start of any other event or marker handler.
  - **GC before the deferred work:** without it, after `DropMany` of 1,000 the deferred work ran 4x slower in 4 of 10 runs (4.9-5.8 s, as slow as inside the action), although it ran after the action (`CurrentScope` -1). With `GC.Collect(); GC.WaitForPendingFinalizers(); GC.Collect();` right before it: fast in 5 of 5 runs; the GC took 22-63 ms (the first in a session 0.3-0.4 s). Likely cause: COM wrappers of the action not yet collected ([visio-scan-shapes](visio-scan-shapes.md)).
- Several shapes moved in one action (`Selection.Move`, its Undo/Redo), filter on the transform cells: the first `CellChanged` already sees every shape at its new place, so geometry checks in the handler (e.g. [touching shapes](visio-spatial-touching.md)) see the final state.
- `CellChanged` also fires for cells whose **result** changes through a formula (one edit, 4 events incl. dependent cells of another shape). It also fires when only the **formula** changes and the result stays the same: at Undo/Redo of a User cell switching between `SETATREF(Sheet.n!User.X)` and its inherited master formula, both with result `""`, the handler saw the cell (filter on the User section; Visio 2019 build 20527, in-process add-in, 2026-11; seen through what the handler did, no event count). Contrast: writing the same value again fires nothing (table above). A master edit fires per instance: label of a Prop row in a master with 6,500 instances = 6,500 events; a value change in the master = one event per inheriting instance plus its dependents.
- **Master edits often fire nothing in the instances** (Visio 2019 build 20527, document `EventList`, filtered `CellChanged`, edit by `Master.Open()`, cell `FormulaU`, `Close()`, 2026-11): the master's own shape always gets its event (`cell.Shape.Parent` is the `Master`), the instances not when the master formula held an escaped quote (`""`, e.g. any JSON text such as `{"a":1}`) when they were made: no instance event for any later edit, also after save + reopen, until once a value without `""` was set; texts like `{x}`, `[1]`, 150 plain characters fire every time (exact rule unverified). Rows the master gains fire nothing in the instances either. To follow master edits, handle the master shape's event and read the instances yourself:
  - `Master.Open()` edits a copy with its own `ID` and `NameU` (`Master.13`), the master's `BaseID` and (until `Close`) its `UniqueID`; `Close()` after a change gives the master a new `UniqueID` (without change it stays: [visio-master-versions](visio-master-versions.md)). Remember the `BaseID`, not the ID.
  - `VisioIsIdle` can come between the write into the copy and `Close()` (seen from an out-of-process script): the instances still hold the old value then. Read only once no second master with that `BaseID` (the open copy) is in `Document.Masters`.
  - Instances: `page.CreateSelection(visSelTypeByMaster, visSelModeSkipSub, master).GetIDs(out ids)` per page ([visio-scan-shapes](visio-scan-shapes.md)).
- `SetFilterSRC` ranges are rectangles: `243, 0, 0, 243, 32767, 0, -1` = value column of every Prop row only; a `Label` change then fires nothing.
- Layer membership: `Layer.Add(shape, 0)` and `Layer.Remove(shape, 0)` fire `CellChanged` of `LayerMember` (section `visSectionObject` 1, row `visRowLayerMem` 6, cell `visLayerMember` 0; filter `1, 6, 0, 1, 6, 0, -1`). It has the section of the transform cells: a second `AddAdvise` with its own sink object keeps it apart from a move handler, without a `cell.Row` read per move event. A move fires nothing in that range. Cells of the `DocumentSheet` fire `CellChanged` on the document's `EventList` too (Visio 2019 build 20625, in-process add-in, actions by COM, 2026-12).
- A cell written in `ShapeAdded` (drop, paste, duplicate) or `BeforeShapeDelete`, in the shape itself or in another shape: **same Undo step** as the user's action; Undo and Redo take it along. Same for cells of shapes on other pages written in `BeforePageDelete`: one Undo brings the page and the cells back, Redo deletes the page and writes them again.

## Rows added or deleted

Measured with Visio 2019 C2R x64 build 20625 (2026-12), document `EventList.AddAdvise(CellChanged)`, sink in an out-of-process script and the VSTO add-in, a `User` row added to the document sheet together with a shape cell in one undo scope (`AddNamedRow`, then `.Prompt` and value written), 4 runs.

- `AddNamedRow` + writes: `CellChanged` for each cell (value and `.Prompt` first with `0`/`""`, then with what was written).
- Writes of the add-in itself (e.g. in a ribbon click handler, VSTO add-in, 2026-12): its own sink's `CellChanged` runs **inside** the write call (stack: handler under `Shape.AddNamedRow`), before the next line of the writing code. So a handler that treats a new value as user input sees the new row's `0` (a `Prop` row added to a shape: formula `0`, `ResultStr` `0,0000` in a German locale) before the code writes the real formula. Guard: a flag set around the writes (`try`/`finally`) that the handler checks.
- Undo: `CellChanged` for both cells of the row, `IsUndoingOrRedoing` true; `Name` and `FormulaU` readable, `ResultStr` throws `Unexpected end of file`. The row is gone afterwards.
- Redo: the row comes back with its values; `CellChanged` for both cells after the shape cells, but reading them **in the event** threw in 3 of 4 runs (`FormulaU`: `An exception occurred`; in the add-in `ResultStr`: `COMException 0x86DB03EA` "Out of memory"). Read such cells after the action (`ExitScope`, idle), and catch `COMException` in the handler: an uncaught throw there may tear down state the handler keeps.
- Undo of rows the add-in added to a **shape** (one undo scope: `AddNamedRow` of 6 `User`/`Prop`/`Actions` rows, then their formulas; VSTO add-in, build 20625, 2026-12; COM `Undo()` and UI command `DoCmd(1017)` alike): `CellChanged` for the rows' cells comes under names without the row name, e.g. `User.Value[124]`, `User.Prompt[36]`, `Prop.Value[124]`; never `User.MyRow`. Redo (`Redo()`, `DoCmd(1018)`): by name (`User.MyRow`, `User.MyRow.Prompt`). A handler that matches cell names misses such an Undo: treat a name with `[` during Undo/Redo as "a row of `cell.Shape` went" and read the shape after the action. `ExitScope` ends both with scope 1017 `Undo` / 1018 `Redo`.
- `DeleteRow` by COM: **no** event. Its Undo: one `CellChanged`, only for `.Prompt` (readable). So a handler cannot follow rows by events alone: ask the sheet (`CellExistsU`) when it matters.

## Writes in the handler and Undo

- Written directly in the marker handler or the `CellChanged` handler (guarded by `IsUndoingOrRedoing`): **same Undo step** as the change that fired it, also when the handler opens its own undo scope. One Undo takes back both, Redo brings both.
- Written later, in `VisioIsIdle` or in the next `ExitScope`: an Undo step of its own; one Undo takes back only the handler's write.
- Collect work once per action without an extra Undo step: in `ShapeAdded` note the shape IDs; in `Application.ExitScope` queue one marker (`Application.QueueMarkerEvent("/myapp /cmd=Added")`) if work is noted; the marker handler (own undo scope) does the writes. Measured (Visio 2019 C2R x64, 2026-11, VSTO add-in, actions by COM: `Drop`, `DropMany`, `Duplicate`, `Paste`, Undo, Redo): the marker came after the action's outer `ExitScope` (scope IDs 1246 Drop On Page, 1869 Drop On Many Page, 1166 Duplicate, 1158 Paste; `CurrentScope` -1 in the handler). Undo (scope 1017) and `Page.Duplicate` (2383) end with an `ExitScope` too: work of shapes added by Undo/Redo that writes nothing can run right there, without a marker; one Undo took back the copy and the marker's writes, Redo brought both and fired `ShapeAdded` with `IsUndoingOrRedoing` `True` (do not collect then). Same for a marker queued in `ShapeAdded`, but that one slows the rest of the action ([visio-shapesheet-calls](visio-shapesheet-calls.md)). Mouse and keyboard actions: _unverified_.
- Take back a user edit from code (e.g. a list item that means "ask me" instead of a value): note it in `CellChanged` (not Undoing), call `Application.Undo()` in the next `VisioIsIdle`. Measured Visio 2019 build 20527 (2026-11), fixed list in the Shape Data window on a page, 1 and 3 shapes: idle came shortly after (duration not reliable, slow machine), `Undo()` restored each shape's own old value and closed the window's in-place editor; the `CellChanged` events of the Undo (Undoing true) arrive after `Undo()` returns. The edit then sits on the Redo stack (`Redo Shape Data`): a Redo brings the item back, Undoing true. A modal WinForms form shown right after from the same idle handler (owner = main window) works; after it closes the focus is on the Visio main window, not back in the Shape Data window.
- Written in `VisioIsIdle` **without** an own undo scope (plain `FormulaForceU` from the add-in): afterwards Undo and Redo changed nothing, neither the write nor the user's action before it (Visio 2019 build 20527, VSTO add-in, action by COM `Selection.Move`, measured 2026-11-11). With `BeginUndoScope`/`EndUndoScope(id, true)` around the writes: an Undo step of its own as above. So wrap idle writes in a scope.
- Same reads (~100 COM calls per shape) in the `CellChanged` handler of a COM `Selection.Move` vs in `VisioIsIdle` afterwards (2026-11-11, same laptop): 1,000 shapes on battery 7,438 vs 2,064 ms, on mains 5,585 vs 4,705 ms; 250 shapes on battery 1,448 vs 880-1,364 ms. No reliable gain, far below the 10x seen for `ShapeAdded` of a paste; together with the Undo behavior above, deferring to idle does not pay off for moves.
- A write during Undo that changes a value clears the Redo stack. `CellChanged`: skip when `IsUndoingOrRedoing`. Marker: no guard possible; write only when the value differs (Undo already restored a value derived from the restored cells, so the write is a no-op and Redo survives).

## Gotchas

- An out-of-process probe killed while its events were advised left that Visio session without any `Application` events (`MarkerEvent`, `CellChanged`, `ExitScope` ...) for later probes; only a sink added by `EventList.AddAdvise` still got events. Restart Visio between probe runs that may crash. Cause _unverified_.
- `Visio.InvisibleApp`: `VisioIsIdle` fires all the time (a few per second); do not use it to detect "quiet". `Quit()` hung with a VSTO add-in loaded; end the process found by comparing `Process.GetProcessesByName("VISIO")` before and after start.

Related: glue and container events [visio-glue-events](visio-glue-events.md); marker cells and context strings [visio-shapesheet-calls](visio-shapesheet-calls.md); paste/delete give no glue event either.
