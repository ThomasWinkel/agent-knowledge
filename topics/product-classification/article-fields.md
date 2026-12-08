---
title: Basic article fields
description: Read when naming the basic fields of a parts/article table (own number, maker number, type, short text, unit, GTIN, supplier, accessories, data sheet) - names in BMEcat, ECLASS, EPLAN, shops, ERP.
---

# Basic article fields

How standards and tools name the few fields every article/part table has. Use it to pick column names users recognize. German names in quotes are the sources' own words.

## Whose number

Every party has its own number for the same item; standards keep them apart by the owner, not by "article" vs "order" number.

| Number | BMEcat 2005 | ECLASS | EPLAN 2026 | Others |
|---|---|---|---|---|
| Buyer's own (company, ERP) | `BUYER_PID` "Artikelnummer des einkaufenden Unternehmens" (optional, several by `type`) | - | `ERP / PDM numbers` / "ERP- / PDM-Nummern" (up to 10, each unique; before 2026 one `ERP number`); EPLAN's own key is `Part number` / "Artikelnummer" (+ `Variant`) | ERP fields per system: [item-master](../erp-data-model/item-master.md); electronics: internal/customer part number (IPN/CPN) |
| Manufacturer's | `MANUFACTURER_PID` "Artikelnummer des Herstellers" (optional, 50) | AAO676 "product article number of manufacturer" / "Herstellerartikelnummer" | not on the Properties tab; API lists a part property `Order number` (whose: unverified) | maker pages: Siemens "Article number" / "Artikelnummer" (old MLFB "order number"), Phoenix Contact "Item number" / "Artikelnummer"; distributors: Mouser "Manufacturer Part Number", RS "Mfr. Part No." |
| Supplier's | `SUPPLIER_PID` "Artikelnummer des Lieferanten" (mandatory; decisive for ordering) | AAO736 "Lieferanten-Artikelnummer"; CAx guide: CAx tools use manufacturer properties only | `Supplier` / "Lieferant" | RS "RS Stock No.", Mouser part number |
| International | `INTERNATIONAL_PID` "Internationale Artikelnummer (z.B. EAN)", standard in attribute `type` (replaces `EAN`) | AAO663 "GTIN" | `Barcode numbers` + `Barcode type` (e.g. `EAN / GTIN`), Prices tab | - |

## Other fields

| Field | BMEcat 2005 | ECLASS | EPLAN 2026 (EN / DE) |
|---|---|---|---|
| Manufacturer | `MANUFACTURER_NAME` | AAO677 "Manufacturer name" / "Herstellername" | `Manufacturer` / "Hersteller" (short + long name) |
| Type | `MANUFACTURER_TYPE_DESCR` "Herstellertypbezeichnung": a name for the product that may be better known than the short description (send with the maker's name) | AAO057 "Product type" / "Herstellerprodukttyp"; BMEcat guideline maps the type element to AAO847 "Produkt-Typbezeichnung" | `Type number` / "Typnummer": not unique, esp. cables |
| Short text | `DESCRIPTION_SHORT` "Kurzbeschreibung/-bezeichnung" (mandatory, 150; ECLASS guideline: up to 80, unique in the first 40 for SAP) | AAW338 "Manufacturer product designation" = "Short product description (Short text)"; guideline display name "Artikelbezeichnung" (AAP805) | `Part: Designation 1..3` / "Artikel: Bezeichnung 1..3" |
| Long text | `DESCRIPTION_LONG` | AAU734 "Manufacturer product description" (long text) | `Part variant description` (Technical data) |
| Unit | `ORDER_UNIT` "Bestelleinheit": unit one orders in, only multiples (crate of 6 bottles), prices refer to it; `CONTENT_UNIT` = content | not in the CAx identification set | `Quantity unit` / "Mengeneinheit" (piece, m, mm²; Prices tab); `Quantity/packaging` / "Menge/Verpackung" |
| Accessory | `PRODUCT_REFERENCE` `type="accessories"` "Zubehör": the referenced item extends the function of the source item; also `consists_of` "Bestandteile" (BOM, optional `quantity`), `base_product`, `diff_orderunit` | not in the CAx guide | accessory lists (`Required`, selectable lists), accessory placement; an accessory has no accessories |
| Data sheet | `MIME_INFO/MIME/MIME_PURPOSE` `data_sheet` "Produktdatenblatt", also `safety_data_sheet`, `normal` (picture); purpose not guaranteed to be interpreted | AAR669 "Data sheet" / "Datenblatt" (document type), AAC311 source path or link | `External documents` / "Externe Dokumente" (up to 20, file or hyperlink); `Image file` (Mounting data) |

## Readings

- The item itself: German "Artikel" in BMEcat text, ECLASS names, EPLAN (and the ERPs Business Central, ERPNext; SAP says "Material", Odoo "Produkt": [terms-de-en](../erp-data-model/terms-de-en.md)). English differs: EPLAN "part", BMEcat 2005 element `PRODUCT` (1.2: `ARTICLE`), ECLASS "product", Siemens "article", ERP "item"/"material"/"product".
- "Designation" in English sources means a short name (EPLAN Designation 1-3, ECLASS AAW338), not an IEC 81346 reference designation.
- Short text names: each source pairs English and German literally (EPLAN Designation / Bezeichnung, ECLASS designation / Artikelbezeichnung, BMEcat short description / Kurzbeschreibung). Take both names from one source: ERP English "Description" with EPLAN/ECLASS German "Bezeichnung" is no translation (description = Beschreibung) and reads as sentences in English, as a unique name in German. "Designation" for the short text does not clash with the reference designation by itself: EPLAN calls the reference designation `Device tag` / "BMK" and uses "designation" in several contexts (part `Designation 1..3`, terminal designation, connection designation, [iec-81346/eplan](../iec-81346/eplan.md)). Literal alternative that says one line: BMEcat's short description / Kurzbeschreibung (long text `DESCRIPTION_LONG`: long description / Langbeschreibung, German name in BMEcat unverified).
- Unit: a CAD/BOM quantity unit (EPLAN) is not the BMEcat order unit (packaging). In an ERP the first maps to the base unit, the second to the purchase unit (fields: [item-master](../erp-data-model/item-master.md)).

## Sources

BMEcat 2005 specification, German (sepia.de copy, read 2026-11); ECLASS-BMEcat Guideline 2005 v1.1 (eclass.eu, read); ECLASS CAx User Guide "1. Common aspects" + known bugs release 15.0 (eclass.eu, read: AAO676 text in 15.0 wrong, correct "unique product identifier of the manufacturer"); eplan.help 2026 `articlesgui_r_eigenschaften.htm` EN + DE and `news_p_artikelverwaltung_eigenschaften_474308.htm` (read); EPLAN API `ARTICLE_ERPNR`, `Order number` (search summary); mouser.com BOM help, Phoenix Contact catalog, RS listings, Siemens Industry Mall help, SAP help, Odoo forum (search summaries), 2026-11.
