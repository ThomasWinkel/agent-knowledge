---
title: Visio document properties by COM
description: Read when code reads or writes Visio Document.Title, Description, Creator, Company etc. - Undo, length cap 2083, line breaks, TITLE() fields, dialog labels, package parts.
---

# Visio document properties by COM

Measured with Visio 2019 C2R (16.0 build 20625), COM from PowerShell, new drawing from a template.

```powershell
$scope = $app.BeginUndoScope('Project data')
$doc.Title = 'My project'; $doc.Description = "Line 1`r`nLine 2"
$doc.DocumentSheet.CellsU('User.MyNumber').FormulaU = '"P-100"'
$app.EndUndoScope($scope, $true)     # one Undo step takes back all three
```

- **Undo:** a property set by COM is undoable. Inside an undo scope it joins the scope's one step (with cell changes); without a scope it is an Undo step of its own; a scope holding only a property change is a step too. `Redo` brings it back.
- **Length:** `Title`, `Description`, `Creator` keep up to 2083 characters; a longer value is cut to 2083 without an error. Check the length before writing if the cut matters.
- **Line breaks:** CRLF, LF, CR and U+2028 are stored as set (also in `Title`) and come back by COM and by the ShapeSheet functions. A text field `TITLE()` shows CRLF as a line break: a footer cell gets two lines. In `docProps/core.xml`, CR is written as `_x000d_`; reopening gives CRLF again.
- **Functions follow at once:** `TITLE()`, `DESCRIPTION()`, `CREATOR()`, `COMPANY()`, `MANAGER()`, `SUBJECT()`, `CATEGORY()`, `KEYWORDS()` in cells and text fields show the new value right after the COM write; no idle or recalc needed.
- **New drawing:** every property empty except `Creator` (the Office user name) and `Language` (LCID).
- **Dialog names** (File > Properties, `DoCmd(visCmdFileSummaryInfoDlg)` = 1009): `Title`, `Subject`, `Author` = `Creator`, `Manager`, `Company`, `Language`, `Categories` = `Category`, `Tags` = `Keywords`, `Comments` = `Description`, `Hyperlink base` = `HyperlinkBase`. Users know the dialog names; COM names differ.
- **Package parts:** `docProps/core.xml` holds `dc:title`, `dc:subject`, `dc:creator`, `cp:keywords`, `dc:description`, `cp:category`, `cp:lastModifiedBy` (Visio writes it on save; no COM property); `docProps/app.xml` holds `Manager`, `Company`, `HyperlinkBase`, `Template` (full path of the template the drawing came from).

## Gotchas

- `DoCmd` of a dialog with `Application.AlertResponse` set returns at once with the error `Cancel.` and shows nothing: set `AlertResponse = 0` before a dialog a test wants to see.
- `Shape.Text` of a shape with a text field returns U+FFFC for the field; `Shape.Characters.Text` returns the shown value.
