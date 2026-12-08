---
title: ERP property systems (classes, characteristics, attributes)
description: Read when technical item properties (ECLASS/ETIM-like) should go into or come from an ERP - SAP classification, BC item attributes, D365 attributes, Odoo properties, ERPNext variant attributes; types, units, storage.
---

# ERP property systems

How ERPs attach technical properties to items without a column per property: a property definition, a class/category that decides which properties apply, a value per item. Same idea as ECLASS/ETIM and [own-data-model](../product-classification/own-data-model.md); the systems differ in data types, units and value storage.

## Compared

| | SAP classification system | BC item attributes | D365 F&O attributes | Odoo 18 product properties | ERPNext item attributes |
|---|---|---|---|---|---|
| Property definition | CABN "Characteristic": `ATNAM` CHAR 30, texts per language in CABNT (`ATBEZ` CHAR 30) | 7500 `Item Attribute`: `ID` Integer, `Name` Text[250]; 7502 `Item Attribute Translation` | attribute + attribute type (PIM: Product information management > Setup > Categories and attributes) | JSON definition on the category: `product.category.product_properties_definition` | `Item Attribute`: `attribute_name` |
| Data types | `ATFOR`: CHAR, NUM, CURR, DATE, TIME, UDEF; `ANZST` length, `ANZDZ` decimals | `Type` Option: Option, Text, Integer, Decimal, Date | Currency, DateTime, Decimal, Integer, Text, Boolean, Reference | boolean, integer, float, char, date, datetime, many2one, many2many, selection, tags (+ separator) | text values, or numeric range (`numeric_values`, `from_range`, `to_range`, `increment`) |
| Unit | `MSEHI` UNIT 3 on the characteristic; values carry `ATAWE` | `Unit of Measure` Text[30] on the attribute (free text, not a unit code) | Integer and Decimal types have a unit of measure | none | none |
| Value list | CAWN allowed values; flags `ATEIN` single value, `ATINT` intervals allowed, `ATSON` additional values | `Item Attribute Value` rows per attribute (type Option = pick list) | Text with `Fixed list`; Integer/Decimal/Currency with `Value range` | `selection`, `tags` | `Item Attribute Value` (`attribute_value`, `abbr`) |
| Class -> properties | KLAH class (`KLART` class type CHAR 3, `CLASS` CHAR 18) + KSML characteristics of a class | attributes mapped to an `Item Category` (table 5722) with default values; items in the category inherit them | attributes on product categories and channels with defaults; products inherit and may override | the item's category holds the definition | none: attributes only for variants (`has_variants` / `variant_of` with `variant_based_on` = Item Attribute) |
| Value per item | AUSP: `ATWRT` CHAR 30 for text, `ATFLV`/`ATFLB` float from/to for numbers, units `ATAWE`/`ATAW1`, tolerances; KSSK assigns object to class; INOB maps object keys | 7505 `Item Attribute Value Mapping`, key `Table ID` + `No.` + `Item Attribute ID` -> `Item Attribute Value ID` | per product (released product attributes) | `product.template.product_properties` (jsonb column) | `Item Variant Attribute` child rows |
| Used for | search, variant configuration, batches (by class type) | filter and search items | search, Commerce channels, pricing, engineering | free item data per category | build variants (color, size) |

## Readings

- SAP class types (`KLART`) separate uses: 001 material class (search), 023 batch class (material/client level; 022 plant level), 300 variant configuration (SAP help + learning.sap.com, search summaries). An item may carry several classes.
- Numbers: SAP stores numeric values as floats from/to (an interval) plus unit; BC stores a value row with `Value` Text[250], `Numeric Value` Decimal, `Date Value` and shares value rows between items; Odoo keeps everything in one JSON column per item.
- Units: only SAP and D365 bind a unit to a property; BC holds free text; Odoo and ERPNext have none. An ECLASS/ETIM property with a unit loses it there unless the unit goes into the name or value.
- No field for an external property ID (ECLASS IRDI, ETIM code) in the tables read (SAP CABN, BC 7500, Odoo, ERPNext); keep the mapping outside or in the property name. ECLASS content in SAP is offered in SAP cloud products (Business Network Asset Collaboration: classes, attributes, code lists, blocks as nested structures; needs an ECLASS license); for SAP ERP only "supported" claims by eclass.eu, no recipe found. PIM tools (Stibo STEP, Informatica Product 360) import ECLASS.
- Inheritance: BC, D365 and Odoo take properties from the category, which matches "class decides which properties apply" in ECLASS/ETIM ([own-data-model](../product-classification/own-data-model.md)). ERPNext has no item properties outside variants.
- Lengths that cut ECLASS data: SAP characteristic name and value CHAR 30.

## Sources

SAP: leanx.eu/en/sap/table/{cabn,cabnt,cawn,klah,ksml,ausp,kssk,inob,tcla}.html (R/3 ERP reference, read 2026-12-08; key fields not shown on the pages); class types: help.sap.com, learning.sap.com "Applying Class Types" (search summaries, 2026-12-08). BC: AL source de-29 `Inventory/Item/Attribute/*.Table.al`, `ItemCategory.Table.al` (read). D365: docs repo `commerce/attribute-attributegroups-lifecycle.md`, `supply-chain/engineering-change-management/engineering-attributes-and-search.md` (read). Odoo 18.0: `odoo/fields.py` (`Properties.ALLOWED_TYPES`, jsonb), `product_category.py`, `product_template.py` (read). ERPNext develop: `item_attribute.json`, `item_attribute_value.json`, `item_variant_attribute.json`, `item.json` (read). ECLASS in SAP: eclass.eu news "Effiziente Nutzung von ECLASS in SAP", SAP blog on Business Network Asset Collaboration (search summaries, 2026-12-08).
