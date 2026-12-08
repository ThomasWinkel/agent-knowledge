---
title: Neutral ERP-ready data model
description: Read when designing own item/partner/BOM tables that should map to any ERP - shared code lists (UN/ECE Rec 20 units, ISO currency/country, Incoterms) and design rules.
---

# Neutral ERP-ready data model

What a tool outside the ERP (CAD, PLM, a configurator) should hold so its items, BOMs and partners map to any ERP. Design rules are the agent's synthesis from [entities](entities.md), [item-master](item-master.md) and [enums](enums.md), not a standard. Properties and classes (property dictionary, value lists, ECLASS/ETIM mapping): [own-data-model](../product-classification/own-data-model.md).

## Code lists

Use international code lists for values that cross system borders; ERPs keep own codes but carry a field for the standard one (BC `Unit of Measure.International Standard Code`, SAP T006 `ISOCODE`).

- Units: UN/ECE Recommendation 20 codes, used by Peppol BIS 3 / EN 16931 e-invoices (Peppol cites Rev. 11, 2015; the aggregated list adds Rec 21 package codes prefixed `X`). Codes seen: `C62` one (unit), `H87` piece, `NAR` number of articles, `XPP` piece (Rec 21), `EA` each, `MTR` metre, `KGM` kilogram, `KMT` kilometre. Several codes mean "piece"; a Swedish e-invoice guide (SFTI) recommends `EA`, Peppol's example is `C62`: pick one per export target. Not verified: `MMT` millimetre, `MTK` m², `MMK` mm², `LTR` litre, `HUR` hour, `SET`, `PR` pair (unece.org refused the fetch).
- Currency ISO 4217 (3 letters), country ISO 3166-1 alpha-2: used by all five systems (unverified per system).
- Incoterms 2020, 11 rules: any mode of transport EXW, FCA, CPT, CIP, DAP, DPU, DDP; sea and inland waterway only FAS, FOB, CFR, CIF. DAT became DPU in 2020. ERPNext has an `incoterm` link on purchase orders.
- GTIN and product classes (ECLASS, ETIM): [product-classification](../product-classification/index.md).

## Design rules

- Two keys: internal immutable ID + user-visible unique item number (uppercase code, <= 18-20 characters to fit SAP classic `MATNR` CHAR 18 and BC `No.` Code[20]). On the CAE side the ERP number is a field of its own (EPLAN `ERP / PDM numbers`: [article-fields](../product-classification/article-fields.md)).
- Short text up to 80 characters, unique in the first 40 if SAP may receive it (ECLASS-BMEcat guideline, see [article-fields](../product-classification/article-fields.md)), long text separate. Texts per language in a child table, not in columns.
- One base unit per item; other units as factor rows (unit, factor to base). Quantities as decimals in the base unit. Store a Rec 20 code next to own unit codes.
- Item kind as a small enum that every ERP can take: `stock`, `non-stock`, `service` (BC Inventory / Non-Inventory / Service; Odoo goods with or without `is_storable`, service; ERPNext `is_stock_item`). Keep "make or buy" (procurement) as a separate field, not in the kind.
- Numbers of other parties in a child table keyed by party and kind (own, maker, vendor, customer, barcode): mirrors BC `Item Reference` and ERPNext `Item Supplier` / `Item Manufacturer`. Maker + maker part number is the pair a CAD tool needs; most ERPs hold it, BC only via references.
- BOM: header (parent item, quantity it makes, unit, version/status) + lines (line no., position text, component item, quantity per, unit). Optional per line: phantom/kit flag, text-only line, scrap %. Status enum close to BC: new, certified/released, in development, closed.
- Partner: one table with role flags (vendor, customer, manufacturer) maps to SAP BP and Odoo; split on export for BC/ERPNext.
- Per-site values (lead time, procurement, cost) are ERP business; a design tool should export the global part only and leave site data to the ERP.
- Status/blocked: separate flags for purchase and sales blocked (BC, ERPNext) map better than one active flag.

## Sources

Rec 20: docs.peppol.eu BIS Billing 3.0 `cbc-InvoicedQuantity/unitCode`; SFTI shortlist units of measure 2019-10-17 (webbutik.skr.se) - search summaries, 2026-12-08. Incoterms: iccwbo.org/business-solutions/incoterms-rules/incoterms-2020 (read 2026-12-08). ECLASS-BMEcat guideline: see [article-fields](../product-classification/article-fields.md#sources).
