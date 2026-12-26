---
title: ERP terms German - English
description: Read when naming ERP concepts in German and English UI or docs - Artikel/Material/Produkt, Kreditor/Lieferant, Debitor/Kunde, Stückliste, Mengeneinheit, Charge, document names; which system says what.
---

# ERP terms German - English

German UI words differ per system, and the same English word maps to several German ones. The table gives the words each source uses; pick one per concept and keep it.

## Master data

| Concept | English (by system) | German (by system) |
|---|---|---|
| Item | SAP material; BC item; D365 product / released product; Odoo product (template/variant); ERPNext item | SAP "Material" (Materialstammsatz, Materialnummer: Wikipedia "Stammdaten"); BC, ERPNext "Artikel" (Artikelkarte, Artikel-Code, Artikelname); Odoo "Produkt" (Produktvorlage, Produktvariante) |
| Item number | material number; No.; Internal Reference; Item Code | Materialnummer; Nr.; Interne Referenz; Artikel-Code |
| Item group | SAP material group; BC item category; Odoo product category; ERPNext item group | Odoo "Produktkategorie"; ERPNext "Artikelgruppe" |
| Variant | product variant; item variant | Produktvariante (Odoo); Artikelvariante (ERPNext) |
| Unit of measure | unit of measure, UoM, UOM | Odoo "Maßeinheit"; ERPNext "Einheit", "Standardmaßeinheit", "Lagermaßeinheit"; general "Mengeneinheit" (Wikipedia "Stückliste") |
| Conversion factor | conversion factor | Umrechnungsfaktor (ERPNext) |
| Vendor / supplier | SAP vendor (S/4HANA: supplier); BC vendor; Odoo vendor; ERPNext supplier | BC "Kreditor" (Kreditorenkarte); Odoo, ERPNext "Lieferant"; SAP/accounting "Kreditor" (Kreditorenstammsatz) |
| Customer | customer | BC (docs) "Debitor"; Odoo, ERPNext "Kunde"; accounting "Debitor" (Debitorenstammsatz) |
| Vendor's item number | SAP Material Number Used by Vendor (`EINA-IDNLF`, info record); BC Vendor Item No.; Odoo Vendor Product Code; ERPNext Supplier Part Number | SAP "Materialnummer beim Lieferanten", "Lieferantenmaterialnummer" (KBA 2302619, 2325963 keywords); BC (docs) list "Item Vendor Catalog" = "Artikel-Lieferantenkatalog"; Odoo "Produktcode des Lieferanten"; ERPNext "Lieferanten-Artikelnummer" |
| Manufacturer part number | Manufacturer Part Number (MPN) | ERPNext "Herstellernummer" |
| Manufacturer | manufacturer | Hersteller |
| Bill of materials | BOM; BC production BOM / assembly BOM | "Stückliste"; BC "Fertigungsstückliste" (also "Produktionsstückliste"), "Montagestückliste"; Odoo kit "Bausatz"; phantom BOM "Phantomstückliste"; Infor LN phantom item "Fiktiver Artikel" (docs.infor.com) |
| BOM kinds (general) | single-level BOM, indented BOM, quantity summary, variant/modular BOM | Baukastenstückliste, Strukturstückliste, Mengenübersichtsstückliste, Variantenstückliste (Wikipedia "Stückliste") |
| Lot / batch | lot, batch | "Charge" (ERPNext, BC docs); "Los" (Odoo: Los-/Seriennummer) |
| Serial number | serial number | Seriennummer |
| Warehouse / location | SAP plant + storage location; BC location + bin; Odoo warehouse + location; ERPNext warehouse | BC "Lagerort"; Odoo "Lagerhaus", "Lagerort" (location type) |
| Lead time | lead time | Odoo "Vorlaufzeit"; ERPNext "Lieferzeit in Tagen"; BC (docs) "Sicherheitsvorlaufzeit" for safety lead time |
| Reorder point | reorder point / level | "Meldebestand" (BC docs, ERPNext) |
| Safety stock | safety stock | Sicherheitsbestand |
| Minimum order quantity | minimum order qty | ERPNext "Mindestbestellmenge"; BC (docs) "Minimale Losgröße" |
| Costing method | costing / valuation method | BC "Kostenmethode"; ERPNext "Bewertungsmethode"; Odoo "Lagerbewertung" (valuation) |
| Unit cost / price | unit cost; unit price | BC "Einstandspreis"; "VK-Preis" |
| Price list | price list | Preisliste |
| Customs tariff number | tariff no., customs tariff number | Zolltarifnummer (ERPNext); German customs "Warennummer" (unverified) |
| Country of origin | country of origin | Herkunftsland |

## Transactions

| English | German (source) |
|---|---|
| request for quotation (RFQ) | Angebotsanfrage (Odoo, ERPNext) |
| supplier quotation | Lieferantenangebot (ERPNext) |
| purchase order | Bestellung (BC docs, Odoo, ERPNext) |
| blanket order | Rahmenbestellung (BC docs) |
| goods receipt | Wareneingang (Odoo); Eingangsbeleg (ERPNext "Purchase Receipt") |
| purchase invoice | Eingangsrechnung (ERPNext); BC posted: "Geb. Einkaufsrechnungen" |
| quotation | Angebot |
| sales order | Auftrag (ERPNext); Verkaufsauftrag (Odoo) |
| delivery note | Lieferschein (ERPNext) |
| sales invoice | Ausgangsrechnung (ERPNext) |
| credit memo | Gutschrift (BC docs: Einkaufsgutschrift) |
| production / manufacturing order | Fertigungsauftrag (BC, Odoo); work order: Arbeitsauftrag (ERPNext) |
| stock entry / movement | Lagerbuchung (ERPNext) |
| master data / transaction data | Stammdaten / Bewegungsdaten (Wikipedia "Stammdaten") |
| post (a document) | buchen (BC) |

## Readings

- "Kreditor"/"Debitor" are accounting words (the open-items account); "Lieferant"/"Kunde" are the business role. BC and SAP use the accounting words, Odoo and ERPNext the role words.
- "Artikel" is the common German word for item (BC, ERPNext, BMEcat); "Material" is SAP's; "Produkt" Odoo's and D365's.
- "Lagerort" means storage location in BC and SAP, but Odoo uses it for its location tree and "Standort" for location in other strings.

## Sources

Odoo 18.0 `addons/*/i18n/de.po` and ERPNext `erpnext/locale/de.po` (msgid -> msgstr, read 2026-12-08); BC: learn.microsoft.com/de-de docs pages listed in [enums](enums.md#sources) (docs translations, not the UI); de.wikipedia.org "Stammdaten", "Stückliste", "Materialwirtschaft" (read 2026-12-08).
