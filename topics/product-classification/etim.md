---
title: ETIM
description: Read when a free classification of electrical/technical products is needed - ETIM model entities, open data license, viewer, relation to ECLASS.
---

# ETIM

Classification model for electrical and technical products (ETIM International); started with electrical products, now also HVAC, plumbing, building materials, shipbuilding, tools.

- License: Open Data Commons Attribution License, "free to use for everyone". Membership (e.g. ETIM North America) only for influence on development and some software tools.
- Model: two levels (product group, product class); synonyms (keywords); features (description, feature type, unit and/or value); values; units. Each entity has a language-independent identifier.
- ETIM Viewer (`viewer.etim-international.com`): search classes by name, class code or synonym; free, no account, 21 languages.
- ETIM and ECLASS are members of each other (since 2006) and harmonize their models (EPLAN glossary, Wikipedia).
- Use: trade and manufacturer data (WAGO bases its article data on ECLASS or ETIM); no ETIM import found in CAE tools ([cae-tools](cae-tools.md)).
- Modelling rules for classes: `ETIM-Modelling-Class-Guidelines-2.0.pdf` on etim-international.com (not read).

## Sources

etim-international.com (about, license info, guidelines), ETIM Viewer about page, Wikipedia "ETIM (standard)", wago.com classification page: search summaries, 2026-11.
