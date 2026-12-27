---
title: Excel page headers with values, by COM or in the file
description: Read when code writes Excel page headers or footers - 255-character limit, PageSetup speed, PrintCommunication losing sections, digits after a font size, filling placeholders in the template file.
---

# Excel page headers with values, by COM or in the file

Excel headers cannot read cells: a template needs placeholders (`{Project}`) that code replaces.

## In the template file, before opening (preferred)

Copy the template to a temporary folder under the same file name (Excel names the new workbook after it), replace the text in the XML, `Workbooks.Add(copy)`, delete the folder. No printer, no Excel calls, works for chart sheets, first and even pages.

- Parts `xl/worksheets/*.xml`, `xl/chartsheets/*.xml`; element `headerFooter` with `oddHeader`, `oddFooter`, `evenHeader`, `evenFooter`, `firstHeader`, `firstFooter`; text `&Lleft&Ccenter&Rright`.
- `&` in a value: `&&` (then XML-escaped).
- A value starting with a digit right after a font size (`&9` + `2026`) reads as size 92026: put a space between.
- Load with `LoadOptions.PreserveWhitespace`, save with `SaveOptions.DisableFormatting`.

## By COM (`Worksheet.PageSetup`)

- **Limit 255 characters for the three sections together, `&L`, `&C`, `&R` included**: one section takes 253, three take 83 each. More: `Unable to set the LeftHeader property of the PageSetup class`.
- Each assignment takes about 100-200 ms.
- **`Application.PrintCommunication = false` ... `true` around several sections of one header keeps only the section written last**; the others stay as they were, without an error. Header and footer do not disturb each other. So: one section of each header and footer per batch.
- `LeftHeader = "l&Cc&Rr"` sets all three in one call, but text already in the center or right section is kept and the new text appended.

Verified 2026-12 with Excel 2019 build 16.0.20729 (PowerShell and a VSTO add-in), printer `Microsoft Print to PDF`. Not tried: no printer installed; a macro template that relies on a trusted location (the copy lies elsewhere).
