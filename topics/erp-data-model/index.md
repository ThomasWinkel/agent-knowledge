---
title: ERP data model
description: "Common structure of ERP systems (SAP, Business Central, D365 F&O, Odoo, ERPNext): core tables, item master fields, enums, EN/DE names, neutral code lists."
---

> **Agents:** read [the knowledge base guide](../../AGENTS.md) first.

# ERP data model

How common ERP systems store items, units, partners, BOMs, orders and stock: technical table and field names, data types, enum values, German and English names. Read before mapping data to an ERP, designing an item/parts/BOM table another system should take over, or naming ERP concepts in a UI. Systems: SAP ERP / S/4HANA, Microsoft Dynamics 365 Business Central (BC) and Finance + Supply Chain Management (D365 F&O), Odoo 18, ERPNext. Odoo, ERPNext and BC facts are read from source code; SAP and D365 from table references and docs; each file names its sources.

## Key facts

- Same core in all: item master + base unit with conversion factors, vendor and customer, item-per-vendor record, BOM header/lines, documents with header/lines, stock per place: [entities](entities.md).
- Item data is split: global (number, texts, unit, group) vs per site/company (procurement, lead time, cost): SAP MARA vs MARC, D365 shared vs released product: [entities](entities.md#patterns).
- Item number lengths: SAP classic `MATNR` CHAR 18, BC `No.` Code[20]; Odoo/ERPNext key on an internal id, Odoo's `default_code` is not unique: [item-master](item-master.md).
- Item kind = stock / non-stock / service in every system (BC enum Inventory, Service, Non-Inventory; Odoo `consu`/`service` + `is_storable`); SAP material types add the production role (ROH, HALB, FERT, HAWA, ...): [enums](enums.md#item-type).
- Costing methods: FIFO, LIFO, average/moving average, standard everywhere; BC adds Specific, D365 date variants: [enums](enums.md#costing--valuation-method).
- German words differ by system: Artikel (BC, ERPNext) / Material (SAP) / Produkt (Odoo); Kreditor/Debitor (BC, SAP, accounting) vs Lieferant/Kunde (Odoo, ERPNext): [terms-de-en](terms-de-en.md).
- For exchange use international code lists (UN/ECE Rec 20 units, ISO 4217, ISO 3166, Incoterms 2020) next to own codes: [neutral-model](neutral-model.md).
- Technical properties (ECLASS/ETIM-like): SAP classification (classes + characteristics), BC/D365 attributes per category, Odoo properties per category (JSON), ERPNext only variant attributes; units only in SAP and D365, no field for an IRDI: [properties](properties.md).
- Whose number is whose (own, maker, supplier, GTIN), maker data standards (BMEcat, ECLASS, ETIM) and properties/classes: [product-classification](../product-classification/index.md); this topic holds only the ERP side.

<!-- BEGIN GENERATED CONTENTS: do not edit, run `python .knowledge-base/manage.py index` -->
## Contents

- [ERP core entities](entities.md) — Read when mapping data to or from an ERP, or designing tables for items, units, partners, BOMs, orders, stock - which table holds what in SAP, Business Central, D365 F&O, Odoo, ERPNext.
- [ERP enums and value lists](enums.md) — Read when defining choice fields that should map to ERP systems - item type, procurement, costing method, lot/serial tracking, planning, BOM type and status, document types and states, partner blocks.
- [ERP item master fields](item-master.md) — Read when choosing the fields, data types and lengths of an item/material/product table that should map to ERP systems - SAP MARA, BC Item, Odoo product, ERPNext Item compared.
- [Neutral ERP-ready data model](neutral-model.md) — Read when designing own item/partner/BOM tables that should map to any ERP - shared code lists (UN/ECE Rec 20 units, ISO currency/country, Incoterms) and design rules.
- [ERP property systems (classes, characteristics, attributes)](properties.md) — Read when technical item properties (ECLASS/ETIM-like) should go into or come from an ERP - SAP classification, BC item attributes, D365 attributes, Odoo properties, ERPNext variant attributes; types, units, storage.
- [ERP terms German - English](terms-de-en.md) — Read when naming ERP concepts in German and English UI or docs - Artikel/Material/Produkt, Kreditor/Lieferant, Debitor/Kunde, Stückliste, Mengeneinheit, Charge, document names; which system says what.
<!-- END GENERATED CONTENTS -->
