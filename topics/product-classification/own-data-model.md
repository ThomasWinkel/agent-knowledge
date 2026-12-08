---
title: Concepts for an own parts data model
description: Read when designing an own, extensible parts/article table that should stay close to ECLASS/ETIM without shipping their content - property dictionary, IDs, units, blocks, mapping.
---

# Concepts for an own parts data model

Ideas both standards share ([eclass](eclass.md), [etim](etim.md)); reusing a concept is not reusing their content. Agent's synthesis, not a measured recipe. Keys, units, BOM and partners for a model that maps to ERP systems: [neutral-model](../erp-data-model/neutral-model.md). How ERPs store such properties: [properties](../erp-data-model/properties.md).

- Property dictionary instead of free columns: each property defined once with a stable ID, a name per language, definition, data type, unit, optional value list. Part rows hold values keyed by property ID.
- The ID never changes; names are translated. So column headers, UI and exports can switch language without touching data.
- Numbers stored as numbers in the unit of the definition (`24` with unit `V`), not text (`24V`): checks, sorting and unit conversion work.
- Value lists for choices (e.g. `AC`, `DC`) with IDs per value, names translated.
- Product class decides which properties apply (a contactor has others than a cable); a part points to one class.
- Repeating blocks for structured data (ECLASS Advanced): e.g. one block per connection point with its cross-section, wires, stripping length.
- Extensible: users add own properties and classes in the same dictionary; give each dictionary entry an optional mapping field (ETIM ID, ECLASS IRDI) so users holding such data can link it; ship no ECLASS content without checking the license ([eclass](eclass.md#license)).
- Versioning: ECLASS IRDIs carry a version; plan for changed definitions (deprecated properties, as EPLAN's import hides them: [cae-tools](cae-tools.md)).
