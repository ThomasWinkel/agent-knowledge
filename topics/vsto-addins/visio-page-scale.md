---
title: Visio drawing scale and shapes
description: "Read when shapes must work on Visio pages with a drawing scale (1:10, 1:100): drop scaling, drag picture, range of eight, paper-size formulas and their cost, paste, scale change, grid, resize, minimum text."
---

# Visio drawing scale and shapes

Page cells `PageScale` / `DrawingScale` set the scale; `DrawingScaleType` says whether the page counts as scaled (`0` no scale, `1`-`5` architectural, engineering, custom, metric, mechanical). Position, size and geometry cells are drawing units; `Char.Size`, `LineWeight`, text margins are page (paper) units.

Measured 2026-12-20/23, Visio 2019 C2R x64 build 20625, COM from PowerShell and real mouse; A3 pages 1:1-1:100.

## Drop scaling (master scale vs page scale)

- Master scale = the master's `PageSheet` `PageScale`/`DrawingScale`/`DrawingScaleType`. "Unmeasured" master = type `0`; "measured" = type `1`-`5`.
- COM `Page.Drop` and a mouse drop from a stencil give the same sizes of 2D shapes (all cases below). Not of 1D shapes (measured 2026-12-23, Visio 2019 build 20625, masters measured 1:1, typed pages): a mouse drop lands at the master's length on paper (a 15.6 mm line: 156 mm drawing at 1:10, 312 mm at 1:20; a Dynamic-connector-based master 20 mm paper at 1:10 and 1:20), COM `Page.Drop` kept the drawing length of the plain line (15.6 mm) and gave the connector 5 mm on paper at 1:10 (not examined). `DropOnPageScale` stayed 100 % in all.
- Unmeasured master on a page of type `1`-`5`: within the range of eight (1:2, 1:5, 1:8) kept in drawing units (so 1/k small on paper); from 1:9 on scaled to paper size, `DropOnPageScale` = k x 100 %. All types `1`-`5` alike.
- Unmeasured master on a page of type `0`: never scaled, even when `PageScale`/`DrawingScale` say 1:100 (scale cells set by code only change the numbers).
- Measured master (1:100) on a page of type `1`-`5`: always kept in drawing units (1:1 page too); on a type `0` page antiscaled by the range of eight (`DropOnPageScale` 1 % at 1:1, 10 % at 1:10).
- Drop scaling writes plain values: `Width = 7MM*ThePage!DrawingScale/ThePage!PageScale` became `69.999999999999 mm` (formula lost). `GUARD(...)` formulas survive (still right), but `DropOnPageScale` is set anyway.
- Only `Width`/`Height` are scaled; constants inside other formulas (`Height-5MM`, pin offsets, header heights) are not: shapes built with such constants look broken after a scaling drop (bar collapsed, stroke moved). Docs: "Visio applies the 'range of eight' rule only to width and height values. Constants in formulas are not adjusted." ([aa201735](https://learn.microsoft.com/en-us/previous-versions/office/developer/office-xp/aa201735(v=office.10))).
- `Masters.Drop(shape)` from a scaled page makes a measured master with that page's scale (shape kept in drawing units on every typed page).
- The master scale can be set afterwards by COM, directly on `Master.PageSheet` (`PageScale`, `DrawingScale`, `DrawingScaleType`; no `Master.Open`/`Close` needed); the master's shapes keep their drawing units. A copy by `stencil.Masters.Drop(master)` and a saved + reopened stencil keep it (measured 2026-12-23).
- Measured 1:1 (`DrawingScaleType 4`, both scale cells equal) vs 1:10 master of the same real-size part: alike on every typed page (1:1-1:100, COM and mouse); on a type `0` page at 1:1 the 1:1 master is kept, the 1:10 one antiscaled to 1/10; on a type `0` page whose cells say 1:10 (only by code) the 1:1 master grows 10x. Pages made in the UI are type `0` only at 1:1 (below): a measured 1:1 master is right on every page a user can make.

## Drag picture (master dragged from a stencil)

Measured 2026-12-24 (Visio 2019 build 20625, real mouse, screen pictures during the drag): what hangs at the mouse depends on the master's scale, not on what the drop will give.

- Within the range of eight: a picture, sized by the master's drawing units. Real-size parts look right; paper-size shapes (`<n>MM*User.Paper`) are wrong by the scale ratio (master 1:1 on a 1:5 page: 1/5 of the size it has after the drop).
- Beyond it (master 1:1 on 1:10 and 1:20, master 1:10 on 1:1): only a dashed frame in the master's paper size. A real-size part measured 1:1 shows a frame 10x too big on a 1:10 page, though the drop is right.
- Master scale = page scale: picture in the right size for both kinds; a 1D line landed with its real length.
- An add-in can set `Master.PageSheet` `DrawingScale` for the drag, also in a stencil opened read-only (`UniqueID` and `Saved` stay). When: `visEvtCodeMouseDown` (fires for docked stencil windows, `Window.Type` 7), work posted by `Control.BeginInvoke`: in the event itself `Window.SelectedMasters` is still the previous selection. `MouseEvent.DragState` Begin is too late (the frame stays).
- Set the scale back at `MouseEvent.DragState` Drop (a `MouseMove` event that comes before Visio drops): the drop then runs as with the untouched master. Do **not** wait until after the drop and set back the copy in the drawing: changing the scale of a document master that has instances left their cells right but their display broken (after a Ctrl+drag copy and a page change, frames and texts of sub-shapes missing or moved).
- Every such write is an Undo step of the application. Open an undo scope at mouse down and end it when Visio is idle and the button is up: kept after a drop (one step with it), dropped after a click or Esc (no step left). `EndUndoScope(id, false)` during the drag took nothing back.
- In a stencil open for **editing** the writes set `Document.Saved` to `False`, also when the undo scope takes them back: a mere click on a master would make Visio ask to save the stencil. Remember `Saved` before the first write and set it back twice: right after setting the master back at Drop (before Visio drops, so a real change such as a Ctrl+drag copy inside the stencil still counts), and after `EndUndoScope(id, false)`. It holds through `EndUndoScope(id, true)`. Undo of a kept drop replays the writes and sets `False` again. (Real mouse, Visio 2019 build 20729, 2026-12-24.)
- A drag into another stencil (hold on its title until it opens, drop in its area) gives a copy with the original scale and lines (same method); a click between Undo and Redo keeps the Redo list.
- Text and line widths stay laid out for the old scale after a cell write on `Master.PageSheet` (tiny text on 1:100; `Master.Export` shows it too). Only a change in `Master.Open()` + `Close()` lays them out again, and that gives the master a new `UniqueID`, so each drop would add another document master. No help: writing `PageScale` instead, toggling `DrawingScaleType`, page size, `Char.Size`/`LineWeight`/margin writes, Undo + Redo, opening a master window, `Open()` + `Close()` without a change.
- Lines can be repaired for the picture: `LineWeight` x factor during the drag, set back at `DragState` Drop. Skip lines with an arrow head: Visio already draws the head at the new scale and adds the line width to it.
- Do **not** do the same with `Char.Size`: the picture gets its text, but the first drop of that master into a drawing copies the line breaks of the enlarged text; text in boxes sized by `TEXTWIDTH` then stands letter by letter although all cell values are right. Setting back in another order or earlier, or reading `BoundingBox`, did not help. A second drop into the same drawing looked right, so test first drops. Boxes by `TEXTWIDTH` also grow by the factor squared, and Visio falls back to the bare frame.
- Drag started by the add-in itself (`Control.DoDragDrop(master, DragDropEffects.Copy)` from a WinForms pane; measured 2026-12-24): same picture rules, same fix, but set the scale back in `QueryContinueDrag` when `e.Action` is `DragAction.Drop` (comes before Visio gets the drop; no Visio event needed) and after `DoDragDrop` for a cancelled drag. Two more steps are needed:
  - `Application.DoEvents()` between the change of the master and `DoDragDrop`: without it the drag shows nothing at all, not even the frame. A return to the message loop (`BeginInvoke`) or `Master.Export` also worked; `ShowChanges` off/on only for a master Visio had not drawn before.
  - `Marshal.FinalReleaseComObject(master)` after the drag. Visio keeps the picture of the first drag as long as the master's COM object lives, and a WinForms control with `AllowDrop` that the drag passes takes references nobody releases (`ReleaseComObject` left 1). Later drags onto a page of another scale then show the old frame or a picture of 1/10 size. Drags from a stencil window have no such memory.
- `Event.SetFilterActions` on the `MouseMove` event: `int[]` pairs threw `An exception occurred.`, `object[]` and `short[]` `Specified array was not of the expected type.`; working form not found.

## Paper-size shapes (same size on paper at every scale)

- One cell `User.Paper = ThePage!DrawingScale/ThePage!PageScale`; sizes, geometry, text box (`TxtWidth`, `TxtPinX`), connection points as `<n>MM*User.Paper`; wrap `Width`/`Height` in `GUARD` (drops and resize otherwise overwrite them). Never in margins (page units: 10x too big at 1:10).
- Real-size shapes whose line + text shall shrink with the scale: `LineWeight = <n>PT*ThePage!PageScale/ThePage!DrawingScale` (same for `Char.Size`).
  Cells inherited from a style or theme stay page units and do not shrink: write them local too (measured 2026-12-23: a drawn rectangle's `LineWeight` `THEMEVAL()` 0.75 pt, the Normal style's text margins 4 pt). Text margins, indents and paragraph spacing are page units as well. `Char.Size` below 1 pt shows as 1 pt (0.65 pt asked at 1:20).
- `Shape.Resize` (and the UI resize) writes a plain value into an unguarded `Width` (no longer follows a scale change); a `GUARD`ed one is not resized.
- Paper-size shape the user may resize: store the paper size in a User cell, let `SETATREF` turn every write into paper size (measured 2026-12-23: COM drop + mouse drop at 1:1-1:20, `Shape.Resize`, `FormulaU`/`ResultIU` writes, mouse drag of side handles, Undo/Redo, scale change, paste between pages of other scales: paper size right in all):
  ```
  User.W = 60 mm          (paper width; User.H alike)
  Width  = SETATREF(User.W,SETATREFEVAL(SETATREFEXPR()*ThePage!PageScale/ThePage!DrawingScale))*User.Paper
  ```
  - The `set_expression` must read the page cells itself. With `SETATREFEXPR()/User.Paper` a scaling drop (from 1:9 on) divides by the master's factor 1 (`User.W` = 600 mm at 1:10: shape 10x too big); within the range of eight nothing is written (cell stays inherited).
  - Every write stores its value in the formula (`SETATREFEXPR(1600 mm)`): `Width` turns local, later master edits of that cell no longer reach the instance. A `ResultIU` write stores a unitless number in `User.W` (internal inches; still right).
  - Code that sizes it (`Shape.Resize`, fit to text) goes through the `SETATREF` too: no special case.
  - `TEXTHEIGHT(TheText,TxtWidth)` returns drawing units (10x at 1:10): a fit-to-text height is `TEXTHEIGHT(...)+<n>MM*User.Paper`, rounded to a paper grid `2.5MM*User.Paper`.
  - Rejected: `SETATREFEXPR()*DropOnPageScale/...` (stores a percentage; a paste onto a 1:1 page set `DropOnPageScale` to 100 %: shape 10x too big).
- A right tab stop at the text edge, `Tabs.Position = Width-LeftMargin-RightMargin`, misses on a scaled page (`Width` drawing units, margins paper): at 1:10 the tab fell back to a default stop right after the text (seen); `Width/User.Paper-LeftMargin-RightMargin` should fit (_unverified_).

## Paste, scale change, groups

- Copy + paste between pages of other scales keeps drawing units: plain shapes change their paper size by the scale ratio, formula shapes stay right; no drop scaling, `DropOnPageScale` unchanged. Pasted from 1:10 onto 1:1 the selection landed far off the page (distances kept in drawing units).
- Changing the scale later (cells or Page Setup): positions stay in drawing units, so the drawing shrinks toward the page origin on paper (1:1 -> 1:10: everything in the lower-left tenth); paper-size formula shapes keep their paper size and overlap; plain shapes shrink.
- A group keeps its size when paper-size members grow on a scale change; members keep their drawing positions inside it.

## Cost of paper-size formulas

Measured 2026-12-23 (build 20625, add-in events off, `EventsEnabled = 0`): 500 and 2000 instances of grouped masters (4-6 subshapes, all sizes follow the top shape's `Width`/`Height`), only the top shape given `User.Paper` + `GUARD(<n>MM*User.Paper)` + connection points; two runs, spread below 10 % except where noted.

- File size: on a page whose scale differs from the master's, Visio saves each instance's results of every inherited cell that depends on the scale (`<Cell N='X' V='…' F='Inh'/>` for pins, sizes, geometry, text box, begin/end of every subshape): ~57 cells per instance instead of 2 (`PinX`, `PinY`). 2000 instances at 1:10: page XML 8.0 MB vs 1.2 MB, `.vsdx` 621 KB vs 181 KB. Same formulas on a page at the master's scale: nothing extra written (185 KB). The extra cells follow the page's current scale, not the scale at drop: 500 instances dropped at 1:10, page then set to the masters' 1:1 and saved: 28750 -> 1875 cells, 224 -> 116 KB (set back to 1:10: as before); left over only one local `DropOnPageScale` per instance that was scaled at drop. Plain shapes without scale formulas: no change.
- Drop (COM `Page.Drop` each): +5 % at the master's scale, +20 % at 1:10 (19.5 vs 16.4 ms per instance).
- Copy + paste of all: also on a page at the masters' scale, not only where the scales differ (2000 instances, two runs; page 1:1 with 1:1 symbol masters, a quarter of the instances from a 1:10 master: copy +29-34 %, paste +51-53 %; page 1:10: copy +26-50 %, paste +29-36 %; plain shapes 16-17 s each). Cause not separated (the formulas themselves, or the instances of the other master scale).
- Scale change of the page (`DrawingScale`, also Undo/Redo of it): 2000 instances 4-9 s vs 1.3 s for plain shapes; 500: 1.25 s vs 0.33 s. (1:1 -> 1:2 took 8-9 s, 1:10 -> 1:20 4-5 s; cause not examined.)
- Open, save, other page cells (`PageWidth`): no difference.

## Grid, routing, others

- Page scale from a drop-down (measured 2026-12-23): page Shape Data fixed list `1:1;1:2;...` -> `User.K = IF(LOOKUP(Prop.Scale,Prop.Scale.Format)=0,1,IF(...))`, `DrawingScale = PageScale*User.K`, `PageWidth = 420MM*User.K` (paper size kept), grid `2.5MM*User.K`, `DrawingScaleType` 1-5. A choice rescales at once; paper-size formula shapes follow, positions stay in drawing units (as any scale change).
- `XGridSpacing`/`YGridSpacing` are drawing units: fixed 2.5 mm = 0.25 mm on paper at 1:10. `2.5MM*DrawingScale/PageScale` in the page cell keeps a 2.5 mm paper grid and follows later scale changes; mouse moves then snap to it.
- A new page (UI `visCmdNewForegroundPage` 2361, `visCmdInsertPageTab` 2202, COM `Pages.Add`) copies scale, `DrawingScaleType` and size of the page the window shows, but the grid formula only as its value (`25 mm` plain from a 1:10 page): a later scale change leaves that grid. An add-in can write the formula again on `PageAdded` (measured 2026-12-23).
- `LineToNodeX`, `LineToLineX`, `BlockSizeX`, `AvenueSizeX` keep their mm values on a scaled page (drawing units).
- `LineWeight` (and other page-unit cells) read in a geometry or size formula counts as a drawing length: `Width*0.5-LineWeight*0.5` in a paper-size shape is 10x too thin on paper at 1:10; multiply by the paper factor.
- `Rounding` (line format) and a container's `User.msvSDContainerMargin` are drawing units too (measured 2026-12-23: 15 mm rounding looked 1.5 mm on paper at 1:10; a `3 mm` margin left a 0.3 mm paper gap at 1:10, `3MM*ThePage!DrawingScale/ThePage!PageScale` 3 mm at 1:1 and 1:10).
- Dimension shapes (`DIMENG_M`) show the drawing distance (300 mm at 1:10 for 30 mm on paper), text 8 pt on paper.
- `Page.Import` of a picture: same paper size at any scale.
- A background page 1:1 behind a scaled foreground page prints its shapes at paper size: a border can come from an unscaled background page.
- Minimum text: `Char.Size` below 1 pt shows as 1 pt (PDF 0.96 pt). Lines have no cell minimum, but the PDF export writes lines below 0.14 pt as 0.14 pt.

## Gotchas

- Setting only `PageScale`/`DrawingScale` by code (type stays `0`) is not what Page Setup produces: drops then behave like an unscaled page. Set `DrawingScaleType` too when testing.
- Page Setup, tab Drawing Scale (measured 2026-12-23, English UI): `Custom scale` writes type `3`, `Pre-defined scale` (Metric) type `4`, `No scale (1:1)` type `0` with both scale cells equal (after a metric 1:1000 they stayed `1 m : 1 m`). Each choice keeps the paper size (`PageWidth` = paper x scale); the grid cells stay as they were. Microsoft's metric templates (Visio 2019, `*_M.VSTX`): scaled ones are type `4` (1:10-1:200), org charts type `3` at 1:1, all others (and `Documents.Add("")`) type `0` at 1:1.
- Microsoft's own masters: schematic symbols use `Width = <n>MM*ThePage!DrawingScale/ThePage!PageScale` without `GUARD` (lost on a scaling drop); furniture is measured at 1:100 with fixed `LineWeight`; only map shapes scale line + text with geometry.
