---
title: Rewriting VSDX parts without Visio
description: Read when code writes a changed copy of a saved .vsdx without Visio (edits cell values, removes shapes or the preview picture), so that Visio opens it unchanged otherwise.
---

# Rewriting VSDX parts without Visio

Recipe for a copy of a saved `.vsdx` with some cell values changed (e.g. data removed before a drawing is given away). Measured 2026-12 with Visio Pro 2019 C2R x64 (build 20625): a package rewritten this way opened by COM `Documents.OpenEx` without a repair message, and `Cell.ResultStr` gave the new values.

- New `ZipArchive` (`Create`), entries in the source order, same names; copy every part you do not change byte by byte (`entry.Open().CopyTo`).
- Load a changed part with `XDocument.Load(XmlReader.Create(stream, new XmlReaderSettings { DtdProcessing = DtdProcessing.Prohibit, XmlResolver = null }), LoadOptions.PreserveWhitespace)`: shape `<Text>` is mixed content; without it whitespace-only text nodes (a space between `<cp/>` and `<pp/>`) are lost.
- Save with `XmlWriter.Create(entryStream, new XmlWriterSettings { Encoding = new UTF8Encoding(false), NewLineHandling = NewLineHandling.Entitize })`. The default `NewLineHandling.Replace` turns `\n` in `<Text>` into `\r\n` (measured); `None` writes a `\r` or `\n` in an attribute raw, and the next XML read turns it into a space (XML attribute normalization). `Entitize` keeps both (`&#xD;`, `&#xA;`).
- Double quotes instead of Visio's single quotes, `/>` with a space, no BOM: Visio reads it.
- New constant string: set `V`, `U="STR"`, remove `F` (no `F` = the formula is the constant `V`: [cell-values](cell-values.md)). Keep `F="Inh"`: the value then comes from the master's cell, so change that one too. Any other `F` would give the old value again on recalculation.
- A row a shape inherits has no element in the instance: change the master part (`visio/masters/masterN.xml`). Skip rows and sections with `Del="1"`.

## Removing a shape

Measured 2026-12 with Visio Pro 2019 C2R x64 (build 20625): a copy with shapes removed this way opened by `Documents.OpenEx` with alerts on (`AlertResponse = 0`) without any message box; Visio saved it again with the same formulas.

- Remove the `<Shape>` element from its parent `<Shapes>` (sub-shapes go with it; a shape inside a group too). Collect its ID and all descendant IDs.
- In the file every reference to a shape of the same page reads `Sheet.<id>!`, also where COM `FormulaU` shows `<NameU>.<id>!` (e.g. `Note.27!`). A shape of another page: `Pages[<name>]!Sheet.<id>!`: not the removed one, even with the same ID.
- Glue: drop each `<Connect>` of the page's `<Connects>` whose `FromSheet` or `ToSheet` is a removed ID (an empty `<Connects>` can go). The glued end's cells (`BeginX`/`EndX`/`EndY`, `F="PAR(PNT(Sheet.<id>!Connections.X1,...))"`): drop `F`, keep `V` + `U`: the end stays where it was, unglued (`Connects.Count` right, `FormulaU` the constant, e.g. `220 mm`).
- Containers: the container's `Relationships` cell holds `F="SUM(DEPENDSON(1,Sheet.<a>!SheetRef(),Sheet.<b>!SheetRef()))"` (its members), each member's `F="SUM(DEPENDSON(4,Sheet.<container>!SheetRef()))"`. Remove the removed shape's `,Sheet.<id>!SheetRef()`; `GetMemberShapes` then lists the rest. No `SheetRef()` left: remove the whole `Relationships` cell (if the master has none): `GetMemberShapes(0)` empty, `FormulaU` = `FALSE`, as a container that never had members.
- Any other formula naming a removed shape: drop `F`, keep `V` (the last value becomes a constant).

```csharp
// Relationships formula without the removed members; null = remove the cell.
static string? WithoutMembers(string formula, ISet<string> removedIds)
{
    var kept = Regex.Replace(formula, @",\s*(?<!\]!)\bSheet\.(\d+)!SheetRef\(\)",
        m => removedIds.Contains(m.Groups[1].Value) ? "" : m.Value);
    return kept.Contains("SheetRef()") ? kept : null;
}
```

## Preview picture

`_rels/.rels` has a relationship of type `http://schemas.openxmlformats.org/package/2006/relationships/metadata/thumbnail` to `docProps/thumbnail.emf` (content type by `<Default Extension="emf">` in `[Content_Types].xml`; remove an `<Override>` of that part if there is one). It is a picture of the first page as saved: a copy with data removed still shows it. Leave out the part and its relationship: Visio opens the package without a message and writes a new picture at the next save (measured, same build).

## Gotchas

- The file is the last saved state. No Visio API saves a copy without renaming the open document: save the document first (ask the user) or work on the file as saved.
