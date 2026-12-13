---
title: Estimating from plans
description: "Cost estimating and quoting from drawings and plans across trades: quantity sources, labour standards, surcharges, takeoff tools, offer state and change orders."
---

> **Agents:** read [the knowledge base guide](../../AGENTS.md) first.

# Estimating from plans

How trades turn a drawing or plan into a cost estimate and an offer: where quantities come from, labour per unit, surcharges, which tool computes what, and how the offered state and later changes are priced. Read before designing a calculation, quote or takeoff feature in a drawing tool. ERP side (routings, price lists, hours in projects): [erp-data-model](../erp-data-model/index.md).

## Key facts

- Estimate = plan quantities x unit values (material price, labour time) + surcharges; options/alternatives priced apart: [trade-practice](trade-practice.md).
- Panel building: wiring is about half of manufacturing time (ISW study: 54 h, 49 %), so wire counts drive labour: [trade-practice](trade-practice.md#panel-building-control-cabinets).
- Labour units get difficulty columns and project factors; area trades add waste per material: [trade-practice](trade-practice.md).
- Drawing tools deliver filtered quantity totals; prices and company logic usually sit in Excel or an estimating database: [takeoff-tools](takeoff-tools.md).
- Change order = revised total - original total over comparable items; keep the offered state unchanged (in Germany the deposited Urkalkulation is the presumed base, BGB § 650c): [change-orders](change-orders.md).

<!-- BEGIN GENERATED CONTENTS: do not edit, run `python .knowledge-base/manage.py index` -->
## Contents

- [Offer state and change orders](change-orders.md) — Read when a tool should keep the offered state of an estimate and price later changes - delta method, frozen original estimate, German Urkalkulation (BGB 650c), deleted work.
- [Takeoff and estimating tools - who computes what](takeoff-tools.md) — Read when splitting a calculation between a drawing tool, a spreadsheet and other systems - how takeoff tools (Bluebeam, electrical estimating suites) hand quantities to Excel or a cost database.
- [How trades estimate from plans](trade-practice.md) — Read when designing a calculation or quote from a drawing - cost structure, labour units, panel building time shares, area takeoff with waste, German surcharge costing and cost disclosure, GAEB.
<!-- END GENERATED CONTENTS -->
