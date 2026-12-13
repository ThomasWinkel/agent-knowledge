---
title: Product classification
description: "Product master data standards for parts/article data: ECLASS, ETIM, BMEcat - structure, licenses, which CAE tools import what, concepts for an own parts data model."
---

> **Agents:** read [the knowledge base guide](../../AGENTS.md) first.

# Product classification

Standards that give product data (parts, articles) a shared meaning: a dictionary of product classes and properties, each with a fixed ID, data type and unit, so software reads any maker's data without mapping. Read before designing a parts/article table, an import of manufacturer data, or columns that other systems should understand. Facts come from vendor and association pages (mostly search summaries, 2026-11); each file names its sources.

## Key facts

- ECLASS: cross-industry dictionary, 4-level class tree, properties with IRDI; Basic (flat property set) and Advanced (blocks, structures); applying it needs a paid license: [eclass](eclass.md).
- ETIM: same idea for electrical/technical products, free under the Open Data Commons Attribution License; ETIM and ECLASS are members of each other and harmonized: [etim](etim.md).
- CAE tools: ECLASS Advanced in BMEcat 2005.1 is the agreed import format (ECLASS CAx expert group with Eplan, Zuken, Aucotec, WSCAD, ...); EPLAN's own format is a de facto second; ETIM import in CAE tools not found: [cae-tools](cae-tools.md).
- Basic fields (own/maker/supplier number, type, short text, unit, accessory, data sheet) are named by owner in BMEcat and ECLASS ("Herstellerartikelnummer", "Lieferanten-Artikelnummer"); names per source: [article-fields](article-fields.md).
- Without a license, a tool can still reuse the concepts (property dictionary, language-independent IDs, units, value lists, class -> property set, repeating blocks): [own-data-model](own-data-model.md).
- How ERP systems store items (tables, field types, enums, German/English terms) and technical properties: [erp-data-model](../erp-data-model/index.md), [properties](../erp-data-model/properties.md).

<!-- BEGIN GENERATED CONTENTS: do not edit, run `python .knowledge-base/manage.py index` -->
## Contents

- [Basic article fields](article-fields.md) — Read when naming the basic fields of a parts/article table (own number, maker number, type, short text, unit, GTIN, supplier, accessories, data sheet) - names in BMEcat, ECLASS, EPLAN, shops, ERP.
- [Product data in CAE tools](cae-tools.md) — Read when a CAE/ECAD tool should import manufacturer part data or hold prices - which standard EPLAN, Zuken E3, Aucotec EB, AutoCAD Electrical read, price fields, how makers deliver data.
- [ECLASS](eclass.md) — Read when parts data should follow ECLASS or a tool should read ECLASS data - class tree, properties and IRDI, Basic vs Advanced, BMEcat, license terms.
- [ETIM](etim.md) — Read when a free classification of electrical/technical products is needed - ETIM model entities, open data license, viewer, relation to ECLASS.
- [Concepts for an own parts data model](own-data-model.md) — Read when designing an own, extensible parts/article table that should stay close to ECLASS/ETIM without shipping their content - property dictionary, IDs, units, blocks, mapping.
<!-- END GENERATED CONTENTS -->
