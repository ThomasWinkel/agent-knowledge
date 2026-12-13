---
title: Takeoff and estimating tools - who computes what
description: Read when splitting a calculation between a drawing tool, a spreadsheet and other systems - how takeoff tools (Bluebeam, electrical estimating suites) hand quantities to Excel or a cost database.
---

# Takeoff and estimating tools - who computes what

## Split seen in practice

- Drawing/takeoff tool: measures and counts (length, area, volume, count) per markup, grouped by custom columns (layer, subject, own fields). It may compute simple costs (formula column = quantity x unit price), but prices and company logic mostly live elsewhere.
- Spreadsheet: unit prices, surcharges, offer layout; linked to the takeoff so totals update.
- Estimating suite / ERP: cost database (items, assemblies, labour units), bid summary, change orders, then order and project handling.

## Bluebeam Revu

- Markups List with custom columns; column type Formula computes e.g. area x price; a Choice column can hold base costs (Bluebeam tutorials, search summary).
- Quantity Link (Revu 20 eXtreme, Revu 21 Complete/Max plan): an Excel plug-in links a cell to a measurement total of one or more PDFs, filtered by Markups List columns (Subject, Label, Color, Author, Layer or a custom column); totals update in real time; filters are edited by hand (support.bluebeam.com, read 2026-12-13).
- Export: Markups List summary to CSV/Excel.
- So the price lives in Excel; the drawing only delivers filtered totals. Gotcha: a quantity in Excel is only as complete as its filter: a markup with a wrong column value drops out silently.

## Electrical estimating suites (Trimble Accubid, McCormick, ConEst IntelliBid)

- Takeoff on drawings by symbol counting (Accubid LiveCount, McCormick On-Screen, ConEst SureCount: counts all symbol types at once) into an item/assembly database with material prices and labour units; bid summary with labour adjustments, overhead, profit; change order modules (vendor listings, search summaries 2026-12-13; workflow details not read).

## Electrical CAD

- No electrical CAD found that calculates labour; they hold part prices and deliver part lists: [cae-tools](../product-classification/cae-tools.md#prices-and-times-in-part-data).

## Sources

support.bluebeam.com "Improve takeoffs with Quantity Link" (read 2026-12-13); Bluebeam user manual "Create an estimation tool set", "Using Custom Columns for quantity takeoffs", novedge.com tips (search summaries); simprogroup.com, capterra.com, sourceforge.net listings (search summaries, 2026-12-13).
