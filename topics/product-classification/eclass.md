---
title: ECLASS
description: Read when parts data should follow ECLASS or a tool should read ECLASS data - class tree, properties and IRDI, Basic vs Advanced, BMEcat, license terms.
---

# ECLASS

Cross-industry master data standard for products and services (ECLASS e.V.). Formerly written eCl@ss.

## Structure

- Monohierarchical class tree with 4 levels; every class exists once. Level 4 (commodity class) is described by properties and property values.
- Property: unique IRDI, preferred name, definition, data type; value lists hold the values a property may take.
- IRDI (International Registration Data Identifier): ISO/IEC 11179-6, ISO 29002, ISO/IEC 6523; Supplier + TypeOfSE + Identifier + VersionNumber. IRDIs exist for classes, application classes, properties, units, values, value lists, aspects, blocks, templates.
- Each level-4 class has two application classes:
  - Basic: property set directly at the class (the model before 6.0).
  - Advanced (since 7.0): blocks and structures (e.g. repeated data per connection point); more possibilities, technically more complex. CAE data is defined in Advanced ([cae-tools](cae-tools.md)).
- Size of release 16.0 (November 2025): ~50,000 classes, ~23,000 properties, ~140,000 keywords (eclass.eu, Wikipedia). Look up the current release on eclass.eu.

## Exchange

- BMEcat (XML catalog format): ECLASS CAx User Guide specifies BMEcat 2005.1 for CAx tools.
- ECLASS webservice: retrieval of IRDIs by REST API; free for ordinary members and Concordance licensees, else billed per IRDI (price on eclass.eu); free for research and education.
- AutomationML + ECLASS: integration white paper on automationml.org (not read).

## License

- eclass.eu: "the application of the ECLASS Standard requires a license"; price staggered by company size; via the shop or membership.
- Free: searching and viewing the current releases online (ECLASS content search).
- AutoCAD Electrical 2027 help ("ECLASS Data Import Utility"): "Manufacturers, suppliers, and AutoCAD Electrical users who create or modify product data according to ECLASS standard need ... a paid ECLASS license"; nothing stated for users who only import.
- _Unverified:_ a search summary says the data model is "licensed free of charge for the recipients of the data". Whether software may read maker-supplied ECLASS files, or ship property names/IRDIs, without a license: read the ECLASS terms of use (`ECLASS_Nutzungsbedingungen` PDF on eclass.eu) or ask ECLASS; not checked.

## Sources

eclass.eu technical specification (property, IRDI, classification class), licenses, webservice and content search pages; Wikipedia "ECLASS"; help.autodesk.com AutoCAD Electrical 2027 What's New (read); all others search summaries, 2026-11.
