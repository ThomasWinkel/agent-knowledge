---
title: ERP item master fields
description: Read when choosing the fields, data types and lengths of an item/material/product table that should map to ERP systems - SAP MARA, BC Item, Odoo product, ERPNext Item compared.
---

# ERP item master fields

The fields every ERP item table has, with technical name and type per system. Types: SAP data dictionary (`CHAR n`, `QUAN 13,3`, `UNIT 3`), BC AL (`Code[n]` = uppercase text, `Text[n]`, `Decimal`, `Enum`), Odoo field class, ERPNext fieldtype. Whose number is whose (own, maker, supplier, GTIN) and the BMEcat/ECLASS names: [article-fields](../product-classification/article-fields.md).

## Fields

| Field | SAP MARA | BC table 27 `Item` | Odoo 18 `product.template` | ERPNext `Item` |
|---|---|---|---|---|
| Own item number (key) | `MATNR` Material Number, CHAR 18 (S/4HANA: up to 40 when the extension is on; numeric-only stay 18) | `No.` Code[20]; `No. 2` Code[20] | `default_code` "Internal Reference" Char (not unique; key is `id`) | `item_code` Data, name of the record |
| Short text | `MAKT-MAKTX` (per language) | `Description` Text[100], `Description 2` Text[50], `Search Description` Code[100] | `name` Char, translated | `item_name` Data |
| Long text | long text object | Extended Text | `description`, `description_sale`, `description_purchase` | `description` Text Editor |
| Item type | `MTART` CHAR 4 -> T134 | `Type` Enum "Item Type" | `type` Selection; `is_storable` Boolean | `is_stock_item` Check; `is_fixed_asset` Check |
| Group | `MATKL` Material Group CHAR 9 -> T023; `PRDHA` Product hierarchy CHAR 18 | `Item Category Code` Code[20] | `categ_id` -> `product.category` (required) | `item_group` Link (required) |
| Base unit | `MEINS` UNIT 3 -> T006 | `Base Unit of Measure` Code[10] | `uom_id` (required) | `stock_uom` Link (required) |
| Purchase / sales unit | MARC/EINE order unit (unverified) | `Purch. Unit of Measure`, `Sales Unit of Measure` Code[10] | `uom_po_id` | `purchase_uom`, `sales_uom` |
| Old / other number | `BISMT` Old material number CHAR 18 | `No. 2` | - | - |
| GTIN / EAN | `EAN11` CHAR 18 + `NUMTP` category CHAR 2 | `GTIN` Code[14] | `barcode` Char (on variant) | `barcodes` table `Item Barcode` |
| Manufacturer | `MFRNR` CHAR 10 -> LFA1 (maker is a vendor record) | `Manufacturer Code` Code[10] | - | `default_item_manufacturer` |
| Manufacturer part no. | `MFRPN` CHAR 40 | - (use `Item Reference`) | - | `default_manufacturer_part_no` Data |
| Main vendor + vendor's number | info record EINA | `Vendor No.` Code[20], `Vendor Item No.` Text[50] | `seller_ids` -> `product.supplierinfo` (`product_code`, `price`, `min_qty`, `delay`) | `supplier_items` (`supplier`, `supplier_part_no`) |
| Weight | `BRGEW` gross, `NTGEW` net QUAN 13,3; `GEWEI` unit | `Gross Weight`, `Net Weight` Decimal; `Unit Volume` | `weight`, `volume` Float | `weight_per_unit` Float + `weight_uom` |
| Cost | MBEW (price control S/V) | `Costing Method` Enum, `Unit Cost`, `Standard Cost`, `Last Direct Cost` | `standard_price` "Cost" | `valuation_method` Select, `valuation_rate` |
| Sales price | conditions (pricing tables) | `Unit Price` Decimal | `list_price` "Sales Price" | `standard_rate` |
| Procurement | MARC `BESKZ` CHAR 1 | `Replenishment System` Enum | routes (Buy / Manufacture) | `default_material_request_type` Select |
| Lead time | MARC (unverified) | `Lead Time Calculation` DateFormula | `product.supplierinfo.delay` (days) | `lead_time_days` Int |
| Order quantities | MARC (unverified) | `Minimum Order Quantity`, `Maximum Order Quantity`, `Order Multiple`, `Safety Stock Quantity`, `Reorder Point` | `min_qty` per vendor | `min_order_qty`, `safety_stock`, reorder table |
| Lot / serial tracking | MARC batch flag (unverified) | `Item Tracking Code` Code[10] -> table 6502 | `tracking` Selection | `has_batch_no`, `has_serial_no` Check |
| Customs | MARC (unverified) | `Tariff No.` Code[20], `Country/Region of Origin Code` | (module `account_intrastat`, unverified) | `customs_tariff_number`, `country_of_origin` |
| Blocked / lifecycle | `MSTAE` cross-plant status CHAR 2 -> T141; `LVORM` deletion flag | `Blocked` Boolean, `Sales Blocked`, `Purchasing Blocked`, `Block Reason` | `active` Boolean, `sale_ok`, `purchase_ok` | `disabled` Check, `end_of_life` Date, `is_purchase_item`, `is_sales_item` |
| Division / sector | `SPART` Division CHAR 2; `MBRSH` industry sector CHAR 1 | - | - | `brand` |
| Created | `ERSDA` DATS | `Last Date Modified` (created: system field) | `create_date` (system) | `creation` (system) |

## Readings

- Keys: SAP and BC use the own item number as primary key (code, uppercase, fixed max length). Odoo and ERPNext use an internal id/name; the user-visible number (`default_code`) need not be unique in Odoo. A model meant to map to all should keep a stable internal ID and a separate, unique item number.
- Maker part number is optional and thin in most cores: BC's `Manufacturer` table has only `Code` + `Name`; Odoo has no field. SAP and ERPNext have it.
- Number lengths: SAP 18 (classic), S/4HANA up to 40 with the material number field length extension (SAP Note 2267140 "S4TWL - Material Number Field Length Extension", per SAP Community; length set in "Define Output Format of Material Numbers", never reduced later; some BAPIs keep 18, `MATNR_LONG` for interfaces), BC 20, BC vendor item no. 50, SAP maker part no. 40 (`MFRPN`; lowercase becomes uppercase: KBA 2021171). An exchange format should accept own numbers up to 40 characters and not block longer ones. Maker numbers from BMEcat (`MANUFACTURER_PID`, 50) may not fit SAP `MFRPN` (40).
- Stock vs non-stock is a flag or a type in every system ([enums](enums.md#item-type)); services are items too.
- Many values are per site/company (procurement, lead time, cost): SAP MARC/MBEW, D365 released product, ERPNext `Item Default`.

## Sources

Same as [entities](entities.md#sources): Odoo 18.0 `product_template.py`, `product_supplierinfo.py`, `stock/models/product.py`; ERPNext `item.json`, `item_supplier.json`, `item_manufacturer.json`; BC `Item.Table.al`, `ItemVendor.Table.al`, `Manufacturer.Table.al` (de-29); SAP MARA fields from leanx.eu/en/sap/table/mara.html (R/3 ERP lengths). Rows marked unverified were not seen on a page.
