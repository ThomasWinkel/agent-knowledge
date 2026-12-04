---
title: Rewriting VSDX parts without Visio
description: Read when code writes a changed copy of a saved .vsdx (edits cell values in document, page or master parts) without Visio, so that Visio opens it unchanged otherwise.
---

# Rewriting VSDX parts without Visio

Recipe for a copy of a saved `.vsdx` with some cell values changed (e.g. data removed before a drawing is given away). Measured 2026-12 with Visio Pro 2019 C2R x64 (build 20625): a package rewritten this way opened by COM `Documents.OpenEx` without a repair message, and `Cell.ResultStr` gave the new values.

- New `ZipArchive` (`Create`), entries in the source order, same names; copy every part you do not change byte by byte (`entry.Open().CopyTo`).
- Load a changed part with `XDocument.Load(XmlReader.Create(stream, new XmlReaderSettings { DtdProcessing = DtdProcessing.Prohibit, XmlResolver = null }), LoadOptions.PreserveWhitespace)`: shape `<Text>` is mixed content; without it whitespace-only text nodes (a space between `<cp/>` and `<pp/>`) are lost.
- Save with `XmlWriter.Create(entryStream, new XmlWriterSettings { Encoding = new UTF8Encoding(false), NewLineHandling = NewLineHandling.Entitize })`. The default `NewLineHandling.Replace` turns `\n` in `<Text>` into `\r\n` (measured); `None` writes a `\r` or `\n` in an attribute raw, and the next XML read turns it into a space (XML attribute normalization). `Entitize` keeps both (`&#xD;`, `&#xA;`).
- Double quotes instead of Visio's single quotes, `/>` with a space, no BOM: Visio reads it.
- New constant string: set `V`, `U="STR"`, remove `F` (no `F` = the formula is the constant `V`: [cell-values](cell-values.md)). Keep `F="Inh"`: the value then comes from the master's cell, so change that one too. Any other `F` would give the old value again on recalculation.
- A row a shape inherits has no element in the instance: change the master part (`visio/masters/masterN.xml`). Skip rows and sections with `Del="1"`.

## Gotchas

- The file is the last saved state. No Visio API saves a copy without renaming the open document: save the document first (ask the user) or work on the file as saved.
