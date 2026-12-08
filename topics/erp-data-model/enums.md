---
title: ERP enums and value lists
description: Read when defining choice fields that should map to ERP systems - item type, procurement, costing method, lot/serial tracking, planning, BOM type and status, document types and states, partner blocks.
---

# ERP enums and value lists

Exact stored values (code) and English captions per system; German where a source gave it ("DE"). BC: `value(<int>; "<name>")`, stored as integer. Odoo: Selection key -> caption. ERPNext: Select option text is the stored value. SAP: one-letter/number keys, often customizable per installation.

## Item type

| System | Values |
|---|---|
| SAP `MTART` (T134, customizable) | FERT finished product, HALB semifinished product, ROH raw material, HAWA trading goods, DIEN service, NLAG non-stock material, UNBW non-valuated material, VERP packaging, HIBE operating supplies, ERSA spare parts, FHMI production resources/tools, KMAT configurable material (unverified) (meanings: SAP help + community, search summaries) |
| BC `Item Type` | 0 Inventory, 1 Service, 2 Non-Inventory. DE (MS Learn docs): Lagerartikel, Serviceartikel, Kein Lagerbestand (another page: Bestand, Service, Nicht-Bestand) |
| D365 product type / subtype | type Item or Service; subtype distinct product or product master (variants) |
| Odoo 18 `type` | `consu` Goods (DE Güter), `service` Service (Dienstleistung), `combo` Combo (Kombi); stock kept only if `is_storable` "Track Inventory" (Bestand verfolgen). Before 17.x: `product` storable was a third type (unverified) |
| ERPNext | flags: `is_stock_item` "Maintain Stock" (Lager verwalten), `is_fixed_asset`; no type field |

Common core: stocked item / non-stocked item / service. SAP adds the item's role in production (raw, semi, finished, trading goods).

## Procurement / replenishment

| System | Values |
|---|---|
| SAP MARC `BESKZ` | E in-house production, F external procurement, X both, blank no procurement; E -> planned order, F -> purchase requisition |
| BC `Replenishment System` | 0 Purchase, 1 Prod. Order, 2 Transfer, 3 Assembly (assembly app). DE: Wiederbeschaffungsmethode: Bestellung, Fertigungsauftrag, Montageauftrag |
| BC `Manufacturing Policy` | 0 Make-to-Stock (Lagerfertigung), 1 Make-to-Order (Auftragsfertigung) |
| BC `Reordering Policy` | 0 blank, 1 Fixed Reorder Qty. (Feste Bestellmenge), 2 Maximum Qty. (Auffüllen auf Maximalbestand), 3 Order (Auftrag), 4 Lot-for-Lot (Los-für-Los). DE field: Wiederbeschaffungsverfahren |
| ERPNext `default_material_request_type` | Purchase, Material Transfer, Material Issue, Manufacture, Customer Provided (DE: Fertigung, Materialübertrag, Vom Kunden beigestellt) |
| Odoo | routes on product (Buy, Manufacture, ...), no single field |

## Costing / valuation method

| System | Values |
|---|---|
| SAP price control `VPRSV` | S standard price, V moving average price/periodic unit price |
| BC `Costing Method` | 0 FIFO, 1 LIFO, 2 Specific, 3 Average, 4 Standard. DE: FIFO, LIFO, Spezifisch, Durchschnitt, Standard (field: Kostenmethode / Kalkulationsmethode) |
| D365 item model group, field `Inventory model` | FIFO, LIFO, LIFO date, Weighted average, Weighted average date, Standard cost, Moving average |
| Odoo `property_cost_method` (per category) | `standard` Standard Price, `fifo` First In First Out (FIFO), `average` Average Cost (AVCO); `property_valuation`: `manual_periodic` Manual, `real_time` Automated |
| ERPNext `valuation_method` | blank (= default), FIFO, Moving Average (Gleitender Durchschnitt), LIFO, Standard Cost (Standardkosten) |

## Lot / serial tracking

| System | Values |
|---|---|
| Odoo `tracking` | `serial` By Unique Serial Number, `lot` By Lots, `none` By Quantity (DE: Mittels einzigartiger Seriennummer, Mittels Los, Nach Menge) |
| BC `Item Tracking Code` (table 6502) | Booleans `SN Specific Tracking`, `Lot Specific Tracking`, `Package Specific Tracking`, `Man. Expir. Date Entry Reqd.` |
| D365 tracking dimensions | Serial, Batch, Owner (+ Profile, GTD: Russia only) |
| ERPNext | `has_batch_no` (Hat Chargennummer), `has_serial_no` (Hat Seriennummer), `has_expiry_date` |

DE terms: lot = "Charge" (ERPNext, BC docs) or "Los" (Odoo).

## Units

| System | Values |
|---|---|
| Odoo `uom_type` | `reference` Reference Unit of Measure for this category, `bigger`, `smaller` (than the reference); `rounding` precision (1.0 for pieces) |
| BC `Unit of Measure` | `Code` Code[10], `Description`, `International Standard Code` Code[10], `Symbol` |
| SAP T006 | `MSEHI` UNIT 3 + `ISOCODE` CHAR 3 (T006I) |

ISO/UN codes for units: [neutral-model](neutral-model.md#code-lists).

## BOM

| System | Values |
|---|---|
| SAP BOM category `STLTY` | M material BOM, D document structure, E equipment BOM, K order BOM, S standard BOM, T functional location BOM, P WBS BOM |
| SAP BOM usage `STLAN` (customizable) | 1 production, 2 engineering/design, 3 universal, 4 plant maintenance, 5 sales and distribution, 6 costing (third-party tutorial; SAP help confirms 4) |
| SAP item category `POSTP` (T418, customizable) | L stock item (reservation), N non-stock item (purchase requisition), R variable-size item, T text item, D document item; also I PM structure element, K class item, M phantom (community) |
| BC `BOM Status` (production BOM) | 0 New (Neu), 1 Certified (Zertifiziert), 2 Under Development (In Entwicklung), 3 Closed |
| BC `Production BOM Line Type` | blank, Item (Artikel), Production BOM (Fertigungsstückliste) |
| BC `BOM Component Type` (assembly BOM) | blank, Item, Resource |
| D365 BOM line type | Item, Phantom, Pegged supply, Vendor (subcontractor) |
| Odoo `mrp.bom.type` | `normal` Manufacture this product (Produkt anfertigen), `phantom` Kit (Bausatz); `consumption`: `flexible` Allowed, `warning` Allowed with warning, `strict` Blocked |
| ERPNext | `is_active`, `is_default`, `is_phantom_bom`; line `do_not_explode`, `is_phantom_item` |

## Documents

| System | Values |
|---|---|
| BC `Purchase Document Type`, `Sales Document Type` | 0 Quote, 1 Order, 2 Invoice, 3 Credit Memo, 4 Blanket Order, 5 Return Order (one header table, type in the key). DE purchase: Bestellung, Rahmenbestellung, Einkaufsgutschrift |
| SAP `EKKO-BSTYP` | A request for quotation, F purchase order, K contract, L scheduling agreement |
| SAP `VBAK-VBTYP` (excerpt) | A inquiry, B quotation, C order, E scheduling agreement, G contract, H returns, J delivery, M invoice |
| Odoo `purchase.order.state` | `draft` RFQ (Angebotsanfrage), `sent` RFQ Sent, `to approve` To Approve, `purchase` Purchase Order (Bestellung), `done` Locked (Gesperrt), `cancel` Cancelled |
| Odoo `sale.order.state` | `draft` Quotation (Angebot), `sent` Quotation Sent, `sale` Sales Order (Verkaufsauftrag), `cancel` Cancelled |
| ERPNext `Purchase Order.status` | Draft, On Hold, To Pay, To Receive and Bill, To Bill, To Receive, Completed, Cancelled, Closed, Delivered; plus `docstatus` 0 draft / 1 submitted / 2 cancelled |
| ERPNext `Sales Order.status` | Draft, On Hold, To Pay, To Deliver and Bill, To Bill, To Deliver, Completed, Cancelled, Closed; `delivery_status`, `billing_status`: Not / Partly / Fully + Closed |

Pattern: quote -> order -> receipt/delivery -> invoice; status is derived from delivered and billed quantities. Odoo and ERPNext keep quote and order in one record with a state; BC and SAP keep a document type.

## Partners

| System | Values |
|---|---|
| BC `Vendor Blocked` | blank, Payment, All |
| BC `Customer Blocked` | blank, Ship, Invoice, All |
| ERPNext `supplier_type` | Company, Individual, Partnership; `hold_type` All, Invoices, Payments |
| Odoo `company_type` | `person` Individual, `company` Company |
| SAP BUT000 `TYPE` | 1 person, 2 organization, 3 group |

## Sources

BC enums `ItemType`, `CostingMethod`, `ReplenishmentSystem`, `AsmItemReplenishmentSystem`, `ManufacturingPolicy`, `ReorderingPolicy`, `BOMStatus`, `ProductionBOMLineType`, `BOMComponentType`, `PurchaseDocumentType`, `SalesDocumentType`, `VendorBlocked`, `CustomerBlocked` (AL source de-29, read); BC German captions: learn.microsoft.com/de-de/dynamics365/business-central `inventory-how-register-new-items`, `design-details-costing-methods`, `design-details-planning-parameters`, `production-how-to-create-production-boms`, `purchasing-how-record-purchases` (docs translations, not the UI; read 2026-12-08). Odoo 18.0 Selections + `i18n/de.po` (read). ERPNext doctype JSON + `erpnext/locale/de.po` (read). D365: docs repo `cost-management/*.md` (moving average: field `Inventory model` on `Item model groups`), `bill-of-material-bom.md`, `inventory-dimensions.md` (read). SAP: leanx.eu (BESKZ, VPRSV, STLTY, BSTYP, VBTYP, BUT000 TYPE: read); MTART, STLAN, POSTP from help.sap.com and community search summaries (2026-12-08).
