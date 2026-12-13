---
title: ERP sales prices, quotes, service hours and actual hours
description: Read when prices, rates or quote lines should go into an ERP, or actual hours come back - price lists per currency, quote line types, optional items, service items to project tasks, timesheet keys.
---

# ERP sales prices, quotes, service hours and actual hours

## Price lists and currency

| System | Where a sales price lives | Currency |
|---|---|---|
| SAP | condition records (`PR00` price) per material, customer, price list type, ... | per condition record; converted to the document currency in the order (community answer, unverified) |
| BC | `Price List Line`: `Asset Type` (Item, Item Discount Group, Resource, Resource Group, G/L Account), `Unit Price`, `Minimum Quantity`, `Starting Date` / `Ending Date`, `Work Type Code`, `Variant Code` | `Currency Code` per line; blank = local currency |
| Odoo | `product.pricelist` + items: applied on product / variant / category / all, `compute_price` fixed / percentage / formula (base `list_price`, `standard_price` cost or another pricelist; discount, surcharge, rounding, min/max margin), `min_quantity`, `date_start` / `date_end` | one `currency_id` per pricelist |
| ERPNext | `Item Price`: item, `price_list`, `price_list_rate`, `uom`, `valid_from` / `valid_upto`, optional `customer` | one `currency` per `Price List` |

- Pattern: a price per currency = its own price list (or a currency per price line in BC); the item itself holds at most one list price.
- Prices are dated (valid from / to) and may depend on quantity; a quote copies the price, later price changes do not touch it.

## Quote lines

- BC `Sales Line Type`: blank (comment), G/L Account, Item, Resource (labour/services), Fixed Asset, Charge (Item), Allocation Account. Hours are sold as `Resource` lines; the price comes from resource + work type.
- Odoo `sale.order.line`: products (goods or `service`), `display_type` `line_section` / `line_note` for structure; `sale.order.option` (module `sale_management`) holds optional products (product, quantity, `price_unit`, `discount`) outside the order lines and total; `add_option_to_order` (also from the customer portal) turns one into an order line; `is_present` = product already on the quote. Odoo 19 removed the separate tab (forum report, unverified).
- SAP SD: alternative items in a quotation (entered below the main item, field `VBAP-GRPOS`) are left out of the total; copying the quote to an order takes only main items unless alternatives are selected (help.sap.com 4.6C).
- Odoo `mrp.bom` lines and operations can be limited to variant attribute values; quote options as product variants carry `price_extra` per attribute value (not read).

## Hours in quotes and projects

- BC Projects: `Job Planning Line` with `Line Type` Budget / Billable / Both Budget and Billable, `Type` Resource / Item / G/L Account / Text, `Job Task No.`, `Work Type Code`, quantity, unit cost and unit price; totals in the project currency.
- Odoo: a `service` product with `service_tracking` Task / Project & Task / Project creates, on order confirmation, a task per order line; the line quantity (in a time unit) becomes the task's `allocated_hours` (`sale_project`). Timesheets (`account.analytic.line`: `project_id`, `task_id`, `employee_id`, `unit_amount` hours) book actual time against it.
- ERPNext: `Activity Type` (`costing_rate`, `billing_rate`) = kind of work with rates; `Timesheet Detail`: `activity_type`, `project`, `task`, `hours`, `billing_hours`, `billing_rate`, `costing_rate`, `is_billable`.
- Pattern: planned hours = quote/project line of a service or resource per kind of work; actual hours = timesheet lines keyed by project + task (+ kind of work / resource). An external tool that should get actual hours back must export a stable task key that becomes the project task (or line) key.

## Gotchas

- "Service" means two things: an item type for non-stock goods/services ([enums](enums.md#item-type)) and, in Odoo, the product type that creates project tasks. A pure labour line in BC is a `Resource`, not an item.
- Price list rules (Odoo formula, BC discounts) can compute prices from cost; a quote then shows a price nobody typed. Export the final unit price per line, not the rule.

## Sources

BC: BCApps reference tables `Price List Line`, `Job Planning Line`, `Resource`; enums `Price Asset Type`, `Sales Line Type`, `Job Planning Line Line Type`, `Job Planning Line Type` (read 2026-12-13). Odoo 18.0 `product/models/product_pricelist_item.py`, `sale_management/models/sale_order_option.py`, `sale/models/sale_order_line.py`, `sale_project/models/product_template.py` + `sale_order_line.py`, `hr_timesheet/models/hr_timesheet.py`, `project/models/project_task.py` (read 2026-12-13). ERPNext `develop` doctype JSON `item_price`, `price_list`, `activity_type`, `timesheet_detail` (read 2026-12-13). SAP: help.sap.com 4.6C "Creating Alternative Items", condition currency pages, SAP community (search summaries, 2026-12-13).
