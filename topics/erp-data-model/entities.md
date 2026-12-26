---
title: ERP core entities
description: Read when mapping data to or from an ERP, or designing tables for items, units, partners, BOMs, orders, stock - which table holds what in SAP, Business Central, D365 F&O, Odoo, ERPNext.
---

# ERP core entities

All five systems share one core: item master + units, partners, BOM, documents with header and lines, stock per place. Names differ; the concept table below maps them. Table names are the technical names (SAP/D365 tables, BC table no. + name, Odoo models, ERPNext doctypes).

## Concept map

| Concept | SAP ERP / S/4HANA | Business Central (BC) | D365 F&O | Odoo 18 | ERPNext |
|---|---|---|---|---|---|
| Item, general | MARA "General Material Data" | 27 `Item` | `EcoResProduct` (shared, all companies) | `product.template` | `Item` |
| Item per company / plant | MARC "Plant Data for Material" | (company = database; per location: Stockkeeping Unit) | `InventTable` (released product per legal entity) | `company_id` on template; company-dependent fields | `Item Default` (child table per company) |
| Item texts per language | MAKT "Material Descriptions" | Item Translation | `EcoResProductTranslation` | `translate=True` fields | - |
| Variant | (configurable material KMAT, variant config.) | Item Variant (`Variant Code` on lines) | product master + `EcoResDistinctProductVariant` | `product.product` (always exists, 1..n per template) | `Item` with `variant_of` |
| Item group / category | MATKL material group (T023); MTART material type (T134) | `Item Category Code` | categories (category hierarchies), item group | `product.category` (tree) | `Item Group` (tree) |
| Unit of measure | T006 (+ ISO code T006I) | 204 `Unit of Measure` | `UnitOfMeasure` | `uom.uom` in `uom.category` | `UOM` |
| Item units + conversion | MARM "Units of Measure for Material" (numerator/denominator to base unit) | 5404 `Item Unit of Measure` (`Qty. per Unit of Measure`) | unit conversions | `uom_id`, `uom_po_id` (same category) | `UOM Conversion Detail` (`conversion_factor`) |
| Valuation / cost | MBEW "Material Valuation" | fields on Item | item model group | `standard_price`, category costing | `valuation_rate` |
| Sales data | MVKE "Sales Data for Material" | fields on Item | released product | fields on template | fields on Item |
| Vendor | LFA1 "Vendor Master (General Section)" | 23 `Vendor` | `VendTable` | `res.partner` (`supplier_rank` > 0) | `Supplier` |
| Customer | KNA1 "General Data in Customer Master" | 18 `Customer` | `CustTable` | `res.partner` (`customer_rank` > 0) | `Customer` |
| Party (one record for any role) | BUT000 business partner (S/4HANA, CVI syncs to LFA1/KNA1) | - | global address book (`DirPartyTable`, unverified) | `res.partner` itself | - |
| Item per vendor (vendor's number, price, lead time) | EINA/EINE purchasing info record | 99 `Item Vendor` | external item numbers, trade agreements | `product.supplierinfo` | `Item Supplier` (child) |
| Manufacturer + maker part no. | MARA `MFRNR` + `MFRPN` (MPN material) | 5720 `Manufacturer` (code + name only); item field `Manufacturer Code` | unverified | not in standard | `Item Manufacturer` (maker + `manufacturer_part_no`) |
| Other numbers (customer's, vendor's, barcode) | EAN11 on MARA/MARM | 5777 `Item Reference` (type Customer / Vendor / Bar Code) | external item numbers | `barcode`, `default_code` | `Item Barcode`, `Item Customer Detail` |
| BOM header / line | STKO / STPO; MAST links material to BOM | production: 99000771 / 99000772; assembly: 90 `BOM Component` | `BOMTable` / `BOMVersion` / `BOM` | `mrp.bom` / `mrp.bom.line` | `BOM` / `BOM Item` |
| Purchase document header / line | EKKO / EKPO | 38 `Purchase Header` / 39 `Purchase Line` | `PurchTable` / `PurchLine` | `purchase.order` / `purchase.order.line` | `Purchase Order` / `Purchase Order Item` |
| Sales document header / line | VBAK / VBAP | 36 `Sales Header` / 37 `Sales Line` | `SalesTable` / `SalesLine` | `sale.order` / `sale.order.line` | `Sales Order` / `Sales Order Item` |
| Site / warehouse | T001W plant; T001L storage location | `Location` (+ `Bin`) | storage dimensions Site, Warehouse, Location | `stock.warehouse`, `stock.location` (tree) | `Warehouse` (tree, `is_group`) |
| Stock on hand | MARD (per plant + storage location: unrestricted, quality inspection, blocked) | sum of `Item Ledger Entry` | `InventSum` (unverified) | `stock.quant` | `Bin` (per item + warehouse) |
| Stock movements | MATDOC (S/4HANA, unverified) | `Item Ledger Entry` | inventory transactions | `stock.move` | `Stock Ledger Entry` |

## Patterns

- Master data vs transaction data ("Stammdaten" vs "Bewegungsdaten"): items, partners, BOMs, units are master data; orders, receipts, stock movements are transactions with header + lines.
- Two levels of item data: a global part (number, texts, base unit, group) and a part per organizational unit (SAP plant, D365 legal entity, ERPNext company defaults): procurement, planning, cost, warehouse differ per site.
- Base unit + alternative units: stock is kept in one base unit; every other unit of an item is a factor to it (SAP numerator/denominator, BC qty per unit, Odoo ratio within a category, ERPNext factor).
- One party, many roles: SAP S/4HANA and Odoo store a person/company once and mark roles; BC, ERPNext and classic SAP keep vendor and customer tables apart.
- Sets and kits: the set is a normal item row; its parts lie in the BOM tables, one row per part, joined by item number. No system has a components column at the item, so an export is two tables; a tool with one flat item table needs a join. Link fields: SAP `MAST` (`MATNR`, `WERKS`, `STLAN` -> `STLNR`) -> `STPO` (`POSNR`, component `IDNRK`, `MENGE`, `MEINS`); BC table 90 `Parent Item No.`, `No.`, `Quantity per`, `Unit of Measure Code`; Odoo `mrp.bom` (`product_tmpl_id`, `product_id`) -> `mrp.bom.line` (`product_id`, `product_qty`, `product_uom_id`).
- Whether a set is planned and ordered itself or as its parts is set per item or BOM: SAP phantom assembly = `Special procurement` key in the material master (MRP view), overridden per BOM item by its explosion type; Odoo `mrp.bom.type` `phantom` (Kit); Infor LN phantom flag at the item in the BOM; SAP sales BOM by the header's item category group (`ERLA` header, `LUMF` components; search summary). An external tool needs the same choice per set, not one global switch.
- Lines always repeat item no., quantity, unit, price per unit; the header holds partner, dates, currency, status.

## Sources

Odoo 18.0 source `addons/{product,uom,purchase,sale,mrp,stock,account}` (github.com/odoo/odoo, read 2026-12-08); ERPNext `develop` doctype JSON (github.com/frappe/erpnext, read 2026-12-08); Business Central base app AL source, branch `de-29` of github.com/StefanMaron/MSDyn365BC.Code.History (read 2026-12-08); D365 F&O docs `product-information.md`, `bill-of-material-bom.md`, `inventory-dimensions.md` (github.com/MicrosoftDocs/dynamics-365-unified-operations-public, read 2026-12-08); SAP table headings leanx.eu/en/sap/table/*.html (R/3 ERP reference, read 2026-12-08; `mast`, `stpo` 2026-12-26); sets (read 2026-12-26): help.sap.com "BOM Explosion with Phantom Assemblies", microsoft.github.io/BCApps table `BOM Component`, Odoo 18.0 `mrp_bom.py`, docs.infor.com LN "Fiktive Artikel"; S/4HANA business partner + CVI: SAP community blogs (search summaries, 2026-12).
