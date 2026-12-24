---
title: Visio layers by code
description: "Read when Visio code creates, names, hides, locks or deletes layers, or hides shapes - which layer wins for visible/print/lock, names, copy/paste, containers, layer vs formula hiding."
---

# Visio layers by code

A shape can be on any number of layers of its page (`Shape.LayerCount`, `Shape.Layer[i]`; `Layer.Add(shape, 0)`, `Layer.Remove(shape, 0)`). Membership is stored as layer indexes in the shape's `LayerMember` cell (`"0;1"`), not names. Layer cells: `Layer.CellsC[(short)VisCellIndices.visLayerVisible]` etc.

## Shape on several layers

| Layer cell | Shape is ... | Rule |
|---|---|---|
| `visLayerVisible` | visible | while **any** of its layers is visible |
| `visLayerPrint` | printed, in PDF export | while **any** of its layers has `Print` = 1, **independent of `Visible`**: a hidden layer with `Print` = 1 prints its shapes |
| `visLayerLock` | locked | as soon as **any** of its layers is locked, even if it is visible through another layer |

- To hide shapes by a layer, also set `Print` = 0, and keep the shapes on no other visible or printing layer. Hidden by layer, a shape leaves its containers ([below](#container-membership)).
- `Layer.Delete(1)` deletes only shapes on no other layer, of any kind ([Layer.Delete](https://learn.microsoft.com/en-us/office/vba/api/visio.layer.delete), Remarks). To delete by your own rule, delete the shapes yourself, then `Layer.Delete(0)`.
- Layers come in without code: a connector made by `Shape.AutoConnect` goes on a layer `Connector` (_unverified:_ same for the Connector tool); masters bring their layers along (below). "On no other layer" is rarely true for shapes of a real drawing.

## Container membership

A shape that becomes invisible through its layers (every layer it is on hidden) **leaves its containers at once**: `MemberOfContainers` empty, `CONTAINERSHEETREF(...)` gives its fallback.

- For good: showing the layer again does not bring it back (also when hide and show run in one undo scope). Only Undo of the hide does.
- Same when the shape is added to a hidden layer, when its page is not shown in any window, and when the container is locked (`User.msvSDContainerLocked` = `TRUE`).
- Stays a member: shape still visible through another layer; layer only locked or `Print` = 0; container on the same hidden layer; shape hidden by its own formulas (`NoShow` of each geometry + `HideText`).
- So switching layers off (variants, filters) silently ends the container membership of what they hide, and everything that reads it (`CONTAINERSHEETREF` formulas, code by `MemberOfContainers`). Keep the members (next section), or hide by formula ([Hide by layer or by formula](#hide-by-layer-or-by-formula)).
- `ContainerProperties.AddMember` with a hidden shape throws `Invalid parameter.`; one hidden shape in a selection fails the whole call.

### Keep hidden shapes in their containers

The membership is the `Relationships` cell of both sides: container `SUM(DEPENDSON(1,<member>!SheetRef(),...))`, member `SUM(DEPENDSON(4,<container>!SheetRef(),...))`. Visio respects `GUARD` there: guard the cells, switch the layer, write the plain formulas back, all in one undo scope. Visio does not check again afterwards: the shapes stay members while hidden, also after moving or widening the container and after save + reopen; a container made too small for the shape lets it go.

```csharp
// ids: the containers and those of their members the change hides or shows
var formulas = Read(page, ids);                               // Page.GetFormulasU, visSectionObject / visRowShapeLayout / visSLORelationships
Write(page, ids, formulas.Select(f => $"GUARD({f})"));        // Page.SetFormulas, visSetBlastGuards | visSetUniversalSyntax
layer.CellsC[(short)VisCellIndices.visLayerVisible].FormulaU = "0";
Write(page, ids, formulas);                                   // never leave the container guarded: it could take no new member
```

- Do the same when **showing** the layer: Undo of the show hides it again and would throw the members out. With the guards in both directions Undo and Redo of hide, show, `Layer.Add` and `Layer.Remove` keep the members.
- Writing the formulas back after the hide without a guard also makes the shapes members again, but `CONTAINERSHEETREF` formulas read their fallback in between, and Undo of a later show loses the members.
- One `SetFormulas` call per step: 151 cells 21-41 ms, cell by cell (`FormulaForceU`) 1.4 s; it grows faster than the number of members (501 cells of a container with 1,000 members: 23.6 s for guard on + off).
- A kept member on a hidden **locked** layer: `Duplicate` of the container fails as a whole ([Locked layer](#locked-layer-what-fails)), `DeleteEx(0)` too; `Shape.Delete()` and `DeleteEx(visDeleteNoContainerMembers)` delete the container and leave the members. On a hidden unlocked layer `Duplicate` copies it along, `DeleteEx(0)` deletes it unseen.

## Hide by layer or by formula

What a user can still do with a hidden shape (real mouse and keys, Visio 2019):

| Hidden by | Click | Marquee, Ctrl+A | Container membership | Paste, Ctrl+D |
|---|---|---|---|---|
| Hidden layer | no | no | **lost**, unless [kept](#keep-hidden-shapes-in-their-containers) | works |
| Formula (`NoShow` + `HideText` in every part) | no | **selected** (Delete removes it unseen; the selection outline shows) | kept | works |
| Formula + visible locked layer | no | no | kept | **fails** where the target page has that locked layer ([Locked layer](#locked-layer-what-fails)) |

A click never hits a shape whose geometry is all `NoShow`, whatever its layers. Ctrl+A in the UI = `Window.SelectAll` ([visio-active-window](visio-active-window.md)).

## Layer color

`visLayerColor` = `255` means none (default): the shapes keep their own colors. Any other value (`RGB(0,255,0)`) draws the lines of the layer's shapes in that color; a white fill stays white. `visLayerColorTrans` (`30%`) sets its transparency.

- A shape on **two layers**, one colored and the other uncolored (`255`) or of another color (either order): **no layer color**, the shape shows its own colors. So a layer color marks only shapes on no other layer (or, _unverified_, on layers of the same color).

## Locked layer: what fails

A shape is locked when any of its layers has `Lock` = 1:

- `Window.SelectAll()` skips it ([visio-active-window](visio-active-window.md)); `Window.Select(shape, visSelect)` by code still selects it. In the UI, click, marquee and Ctrl+A skip it, also on a visible layer.
- Hiding or locking a layer deselects its shapes (`Window.Selection` drops them; a selected shape on another layer stays selected).
- Setting `Shape.Text` throws `Requested operation is presently disabled.`; setting a cell (`PinX`) works; `Layer.Add`/`Remove` (also on the locked layer) work.
- **Paste, `Shape.Duplicate` and `Page.Drop(master)` fail** when the target page has a locked layer with the name of one of the shape's layers: `Attempting to change one or more locked layers.` (paste, duplicate), `Inappropriate source object for this action.` (drop). `Shape.Copy` works.
- `Layer.Delete(0)` of a locked layer fails, also when it is empty: `Attempting to change one or more locked layers.` `Shape.Delete()` of a locked shape fails: `Shape protection, container, and/or layer properties prevent complete execution of this command.` Set the layer's `Lock` cell to 0 first (inside the same undo scope, Undo brings the lock back). Renaming a locked layer (`NameU` + name cell, [Names](#names)) works.
- In the UI the same refusal is an Office dialog (`NUIDialog`, modal): `An error (1310) occurred during the action Paste.` (or `Duplicate.`) `Attempting to change one or more locked layers.`; nothing is pasted or duplicated. A selection that only **contains** such a shape fails as a whole: Ctrl+D or Ctrl+C + Ctrl+V of a container whose member is on the locked layer.
- A container with a member on a locked layer, in the UI: arrow keys move the member along; Delete deletes the container and its other members, the locked member stays (no message).
- So locking hidden layers adds no protection (hidden shapes cannot be clicked, `SelectAll` skips them) but blocks pasting and dropping shapes that use the layer.

## Copy, paste, drop

Layers travel with the shape **by name**:

- Target page has no layer of that name: Visio creates it with the **source layer's cells** (visible, print, color). A shape copied from a page where its layer is hidden arrives on a new hidden layer: invisible after paste. Lock: Ctrl+C + Ctrl+V in the UI from a visible locked layer made the new layer unlocked (`Lock` 0).
- Target page has a layer of that name, **ignoring case** (`mylayer:a` for `MyLayer:A`): the shape joins it; the layer keeps the target's cells and name.
- Matched by local `Name`, not `NameU`: a target layer `Name`=`A`, `NameU`=`X` takes a shape from layer `A`; a target layer `Name`=`X`, `NameU`=`A` does not (Visio adds a new layer `A`).
- Same for: paste into another drawing, `Shape.Duplicate`, sub-shapes of a pasted group, `Page.Duplicate` (copies all layers). A master made from a shape (`Masters.Drop(shape, ...)`) stores its layers with their cells; dropping it creates them the same way.

## Names

- `Layers.Add(name)` with an existing name, ignoring case, returns the existing layer (no new one). `Layers.Item(name)` searches the local `Name` ignoring case; `Layers.ItemU(name)` searches `NameU`.
- Case rule = .NET `StringComparer.OrdinalIgnoreCase` (one character to one): `ä`=`Ä`, `é`=`É`; `ß` is not `ss`, `ẞ` or `SS` (`straße` and `STRASSE` are two layers). Differs only for rare letters: Visio also matches `ı`=`I` and `ǅ`=`ǆ`, `OrdinalIgnoreCase` does not; `i`/`İ` differ in both.
- `;` is not allowed: `Layers.Add("a;b")` creates two layers `a` and `b`, then throws `Cannot create object.` Setting `Layer.Name` to a name with `;` throws; writing the formula `"a;b"` into the `visLayerName` cell works (avoid).
- Allowed and kept after save + reopen: `"`, `,`, `'`, `!`, `[]`, `\`, `/`, `|`, `<>`, `*?`, `:`, `#`, `=`, `&`, `%`, `+`, `.`, `{}`, `()`, `~`, `@`, `$`, `^`, umlauts, `Ω€`, leading/trailing spaces, tab, LF, CR, a single space.
- Max 255 characters: longer names are cut **silently**, so two long names can end as the same layer. Empty name: `Add("")` throws `Invalid parameter.`; `Layer.Name = ""` does nothing.
- `Layer.Name = x` changes only the local name, `NameU` stays; `Layer.NameU = x` sets the universal name. Set both when your code finds layers by name.
- **Undo of `Layer.Name = x` is broken**: afterwards the layer still reports the new `Name`, `NameU` is empty, its cells throw `An exception occurred.` (also after a dropped undo scope); only save + reopen shows the old name. Undo of `Layer.NameU = x` and of a formula in the `visLayerName` cell is clean (also inside nested and dropped scopes, case-only renames too). Rename so Undo works:
  ```csharp
  layer.NameU = newName;   // first: the Layer object is stale after the next line
  page.Layers[index].CellsC[(short)VisCellIndices.visLayerName].FormulaU =
      "\"" + newName.Replace("\"", "\"\"") + "\"";
  ```
  The `visLayerNameUniv` cell cannot be set by formula (`An exception occurred.`). Another clean way: add a layer with the new name, copy its cells, move the shapes, `Delete(0)` the old one. Undo scopes: [visio-undo-scopes](visio-undo-scopes.md).
- `Layer.Name = x` accepts a name another layer already has (any case): two layers with the same name. Check uniqueness yourself.

## Gotchas

- **Redo loses page layers** (measured 2026-11-05, Visio 2019 C2R x64 build 20527, COM): `Pages.Add()` + `Page.Drop(master)` (master shape on a layer) in one undo unit, then Undo + Redo: page and shape come back, the page has **no layers**, `Shape.LayerCount` = 0. Same with or without a lock written in the unit, and with an add-in's `PageAdded` handler doing the drop. `Page.Duplicate()` + Undo + Redo: the layer comes back with `Lock` = 0 (was 1). Unaffected: Undo + Redo of a drop on an existing page; Undo of a page delete (layer and lock back). Code that relies on a page layer (e.g. a locked one) must check and repair it later (not during Redo: `IsUndoingOrRedoing`).
- A `Layer` object got by `Layers.Item("dUp")` or `Layers.Add("DUP")` reports the string you passed as `Name` (`dUp`), not the stored name (`Dup`). Read names from `Layers.Item(index)`.
- Removing shapes from all other layers makes hiding by layer reliable, but loses the user's layer assignments for good.

Verified with Visio Pro 2019 C2R x64 by COM automation (`Visio.InvisibleApp`); print by `Document.PrintOut` to `Microsoft Print to PDF` and by `ExportAsFixedFormat`, PDF text checked (2026-10). Visible rule also by hand in Visio. Layer color by `Page.Export` to PNG, pixels checked. Container membership by COM, UI selection, paste and Ctrl+D by real mouse and keys in a visible Visio 2019 build 20625 (2026-12-18). Keeping hidden members by COM in a visible Visio 2019 build 20729 (2026-12-24). _Unverified:_ dragging a container with a locked member by mouse; layer color on text, on colored fills and in print; whether the Layers dialog renames `Name` only or also `NameU`.
