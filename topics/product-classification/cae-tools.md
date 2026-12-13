---
title: Product data in CAE tools
description: Read when a CAE/ECAD tool should import manufacturer part data or hold prices - which standard EPLAN, Zuken E3, Aucotec EB, AutoCAD Electrical read, price fields, how makers deliver data.
---

# Product data in CAE tools

## Agreed format

- ECLASS CAx expert group (since 2007; AmpereSoft, Aucotec, Eplan, WSCAD, Zuken; cross group also ABB, WAGO, Weidmüller): product data standard independent of any CAx system, "an import format for all CAx tools" defined in ECLASS Advanced; exchange format BMEcat 2005.1 (ECLASS CAx User Guide). Uses named: engineering data exchange, drill automation, wire routing; covers function-oriented properties for CAE planning.

## Per tool

| Tool | Imports | Notes |
|---|---|---|
| EPLAN Platform | eCl@ss by BMEcat (since 2.6, eCl@ss 9.0; several versions in 2.9) | import scheme maps eCl@ss segments/classes and properties to EPLAN product groups and part properties; deprecated properties not offered. Eplan Data Portal: "Data Standard based on ECLASS Advanced". ETIM only in the glossary. |
| Zuken E3.series | eCl@ss XML via CADENAS | makers generate E3 libraries from eCl@ss with Zuken's converter (2010/2014 material); Component Cloud (with CADENAS) loads validated parts into the component database. |
| Aucotec Engineering Base | ECLASS Advanced and EPLAN P8 article master data | trade press + aucotec.com. |
| AutoCAD Electrical 2027 | "ECLASS Data Import Utility": XML product data, DWG 2D footprints, IPT 3D models | validates, imports into the catalog database, writes a log and a report; data "in the ECLASS/BMEcat standard from manufacturers". |

ETIM import: not found in any of them.

## Prices and times in part data

- EPLAN parts management, group "Prices" (2.9: tab "Prices / Other"): purchase price per price unit and per packaging, each for Currency 1 and Currency 2 (the two currency codes are a user setting), sales price Currency 1/2 (CSV import names `salesprice1`, `salesprice2`), price unit, quantity unit, quantity/packaging, discount; once per part variant. "Calculate prices" (price per unit <-> per packaging) and "Convert currencies" were removed in 2022. No labour or mounting time property found.
- EPLAN Smart Mounting (shop floor) records processing times per production order; no estimate from it.
- SEE Electrical, WSCAD, ELCAD, E3.series, AutoCAD Electrical: no price or labour time calculation found in product pages (search 2026-12-13); they deliver parts lists for an ERP or a spreadsheet to price.
- ABB e-Design (switchboard tool of one maker): a "Cost Estimate" module reachable from its electrical engineering module (abb.com, no details on labour).

## How makers deliver

- Phoenix Contact: EPLAN Data Portal and an EPLAN P8 file generator for EPLAN, Zuken Component Cloud for E3.
- WAGO: data based on ECLASS (Basic/Advanced) or ETIM; offered through the Zuken Component Cloud among others.
- CADENAS MULTI CAE Data Service: CAE data for makers whose data is not (fully) classified in ECLASS Advanced.
- So EPLAN's own part format is a de facto second standard: a tool that reads it serves users coming from EPLAN (EB does).

## Sources

eclass.eu CAx User Guide + Cross Expert Group CAx; eplan.help 2.8/2.9 (`partsimportbmecatgui_k_start`, `partsimportbmecatgui_r_klassenzuordnung`, `Glossary_o_etim`); Eplan Electric P8 Basic 2026 performance description (read); zuken.com ECLASS resource, blog, Component Cloud pages; computer-automation.de, aucotec.com data import page; help.autodesk.com AutoCAD Electrical 2027 What's New (read); phoenixcontact.com, wago.com, cadenas.de. Unless marked read: search summaries, 2026-11. Prices: eplan.help 2025 `articlesgui_r_eigenschaften` and 2.9 `partsmanagementgui_k_konfigurationcsvartikel` (read 2026-12-13), 2.9 `partsmanagementgui_d_preiseberechnen` + 2022 release notes, eplan.com Smart Mounting, abb.com e-Design workflow (search summaries 2026-12-13).
