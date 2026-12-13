---
title: ERP routings, work centres and labour times
description: Read when times per task or operation should map to an ERP - routing/operation fields, setup vs run time, work centre cost rates, variant-specific operations in SAP, BC, D365, Odoo, ERPNext.
---

# ERP routings, work centres and labour times

A routing (Arbeitsplan) lists the operations to make an item; each operation names a work centre (Arbeitsplatz) and times. The work centre holds capacity and the cost rate per time unit. Cost of an operation = time x rate of its work centre (or a rate on the operation). All five systems split time into a fixed part per order/lot (setup) and a part per unit (run).

## Concept map

| Concept | SAP ERP / S/4HANA | Business Central (BC) | D365 F&O | Odoo 18 | ERPNext |
|---|---|---|---|---|---|
| Routing line / operation | task list operation (PLPO) | `Routing Line` | route operation + operation relation | `mrp.routing.workcenter` (belongs to a BOM) | `BOM Operation` (child of BOM) |
| Work centre | work center (`CRHD`), linked to a cost center | `Work Center` (+ `Machine Center`) | resource / resource group | `mrp.workcenter` | `Workstation` |
| Setup time (per order/lot) | standard value 1 "setup" (by standard value key) | `Setup Time` + `Setup Time Unit of Meas. Code` | setup time (needs setup category) | on the work centre: `time_start` Setup Time, `time_stop` Cleanup Time | `fixed_time` flag on the operation |
| Run time (per unit) | standard values 2/3 "machine", "labor" (up to 6) | `Run Time` + unit; `Lot Size` divides it | run time per `process quantity` | `time_cycle_manual` (minutes, default 60) | `time_in_mins`, `batch_size` |
| Rate | activity type price per cost center (`LAR01`..: activity type per standard value) | work centre `Direct Unit Cost`, `Indirect Cost %`, `Unit Cost`; override `Unit Cost per` on the routing line | cost categories for setup, run and quantity | `costs_hour` "Cost per hour" | `hour_rate` (`Workstation`, copied to `BOM Operation`), `operating_cost` |
| Kind of work for selling hours | activity type | resource `Work Type Code` (price per work type) | category | service product | Activity Type (timesheets) |

## Formulas

- Odoo: expected duration = setup + cleanup of the work centre + ceil(qty / work centre capacity) x `time_cycle` x 100 / `time_efficiency` (`mrp_workorder._get_duration_expected`).
- BC: setup per production order, run per unit; work centre `Unit Cost = Direct Unit Cost x (1 + Indirect Cost % / 100) + Overhead Rate`, per the work centre's time unit; setup cost only with `Cost Incl. Setup` on Manufacturing Setup (docs).
- D365: run time and process quantity are paired (run time = time for that quantity); setup, run and quantity each have a cost category (AX 2012 docs, unverified for current D365).
- SAP: which values an operation carries is set by the work centre's standard value key; the work centre's cost center + activity type give the price (docs; field names `VGW01..06` / `LAR01..06` from a third-party mapping, unverified).

## Variants and options

- Odoo: an operation can apply only to some variants: `bom_product_template_attribute_value_ids` "Apply on Variants" (same as BOM lines). So times follow the chosen options.
- SAP: object dependencies on operations for configurable materials (variant configuration; not read).
- BC, ERPNext: no variant condition on routing lines found.

## Gotchas

- Units: Odoo minutes; BC a unit of measure per time field (setup and run may differ); D365 hours per process quantity. Convert, never assume hours.
- Routings exist for manufactured items. Project/one-off work (installation, commissioning) is usually sold and planned as resource hours on a project, not as a routing: [sales-pricing](sales-pricing.md#hours-in-quotes-and-projects).
- Odoo `time_mode` `auto` replaces the manual time by the average of the last tracked work orders (`time_mode_batch`, default 10): the routing time drifts to actual times.

## Sources

Odoo 18.0 `addons/mrp/models/mrp_routing.py`, `mrp_workcenter.py`, `mrp_workorder.py` (read 2026-12-13). BC: BCApps reference tables `Routing Line`, `Work Center`, `Resource` (read 2026-12-13); learn.microsoft.com `production-how-to-set-up-work-and-machine-centers` (search summary). ERPNext `develop` doctype JSON `workstation`, `bom_operation` (read 2026-12-13). D365: learn.microsoft.com `production-control/routes-operations` (read) + AX 2012 production route form docs (search summary). SAP: help.sap.com work center standard values, operation detail screen (search summaries, 2026-12-13).
