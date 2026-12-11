---
title: Selecting Excel cells of many rows by COM
description: Read when code selects or jumps to Excel cells in many rows by COM - area separator in Range(address), 255-char limit, Union, Goto losing areas, truncated Address.
---

# Selecting Excel cells of many rows by COM

Show e.g. the cells of one column in the rows where problems are. Join following rows (`D5:D9`), part the areas by the region's list separator, keep each address at most 255 characters, `Union` the parts, scroll with `Goto` to the first cell, then `Select` all.

```csharp
var sep = (string)excel.International[Excel.XlApplicationInternational.xlListSeparator];
Excel.Range? target = null;
foreach (var address in addresses)        // e.g. "D3:D5;D9;D12" (sep = ";"), each <= 255 chars
{
    var part = sheet.Range[address];
    target = target is null ? part : excel.Union(target, part);
}
excel.Goto(target!.Areas[1].Cells[1, 1], false);   // scrolls to the first cell
target.Select();                                   // keeps every area
var count = target.Areas.Count;                    // Address may be cut, see below
```

## Gotchas

Measured 2026-12-11, Excel 2019 build 16.0.20625, German Windows (list separator `;`), PowerShell late bound and a C# VSTO add-in:

- `Worksheet.Range("A2,A4")` throws `0x800A03EC`; `Range("A2;A4")` works. The area separator of `Range(address)` through COM is `International(xlListSeparator)`, as for validation lists ([excel-data-validation](excel-data-validation.md)). `Range.Address` still returns `,` (`A2,A4`). A space (intersection) fails too.
- An address over 255 characters throws `0x800A03EC`: split it and `Union` the parts.
- `Application.Goto(range)` does not select all areas of a large multi-area range: 300 one-cell areas -> 265 selected (PowerShell), 193 (C# add-in). `Range.Select()` kept all 300. So `Goto` only the first cell, then `Select`.
- `Range.Address` of a range with many areas is cut at about 255 characters; use `Areas.Count` to know the size.
- PowerShell: `$excel.Union($a, $b)` fails with `Cannot find an overload for "Union"`. Call it by reflection with the unwrapped objects: `$excel.GetType().InvokeMember('Union', 'InvokeMethod', $null, $excel, [object[]]@($a.PSObject.BaseObject, $b.PSObject.BaseObject))`.
- A table found by the name a file reader gives (`displayName` in the table XML) is `ListObject.DisplayName`, not `Name` ([excel-write-table](excel-write-table.md#names)).
