---
title: How trades estimate from plans
description: Read when designing a calculation or quote from a drawing - cost structure, labour units, panel building time shares, area takeoff with waste, German surcharge costing and cost disclosure, GAEB.
---

# How trades estimate from plans

Common structure in all trades below: quantities from the plan x unit values (material price, labour time per unit) = direct costs; then surcharges (overhead, risk, profit) as percentages or lump sums; options/alternatives priced apart. Differences lie in where quantities come from (counts, lengths, areas) and how labour per unit is adjusted.

## Panel building (control cabinets)

- ISW Stuttgart study "Schaltschrankbau 4.0" (12 German companies, small to large; summary in it-daily.net 2018-03-01, read): wiring by schematic averages 54 h = 49 % of manufacturing time; average schematic 320 pages, about 500 wires per cabinet; 16.74 h of that is reading documents. 78 % build cabinets in house; 63 % report high part variety with more than 50 % special share.
- So for labour, wire/connection counts matter as much as device counts. A wire list (from-to, cross-section, length) is the quantity source for wiring time.
- Standard times per wire, terminal or device mounting: no published, sourced values found; firms keep their own (from time recording). One maker claims under 45 s per conductor for its wiring robot (wago.com, marketing, not a manual value).

## Electrical contracting (installation)

- Labour units = hours per item or per length (e.g. per 100 ft of conduit) from a labour unit manual (NECA Manual of Labor Units) or the estimating software's database; columns "Normal", "Difficult", "Most Difficult", picked per project by a score sheet (categories rated 1-5).
- Adjustments on top: installation factors (height, weight, weather, occupied building, duplication; duplication lowers the unit). Units cover direct work only, not supervision. (ecmag.com / ecmweb.com articles, search summaries 2026-12-13.)
- Estimating software keeps items + assemblies (a group of items with material and labour, e.g. "outlet complete"); takeoff = counting symbols and measuring runs on the drawings; vendors name databases of 25,000-55,000 items and 9,500-25,000 assemblies (vendor listings, unverified).

## Area and length trades (landscaping, flooring, interior fitting)

- Quantities by tracing areas and lengths on the plan; volume = area x depth (mulch, soil, gravel in m3 or yd3), counts = area / unit size (pavers, tiles), rolls/pallets = area / roll size.
- Waste factor per material (cuts, breakage, settling); pavers 5-10 % typical (one vendor). Rounding to pack sizes: no sourced rule found; tools convert to rolls/pallets when the pack size is given.
- Coverage rates per material (seed per 1,000 sq ft); each material has its own unit (m2, m3, t, piece, m).

## German surcharge costing (Zuschlagskalkulation)

- Most common method in crafts: direct costs (wages at an average wage "Mittellohn", materials, equipment, subcontractors) + percentage surcharges for site overhead, general overhead, risk and profit -> unit price per bill-of-quantities position.
- Two forms: surcharges at predetermined rates per cost kind (wages, materials, equipment, subcontractors), or end-sum costing ("Kalkulation über die Endsumme"): site overhead, general overhead, risk and profit as project amounts, spread onto the unit prices by a computed rate.
- Public construction bids (VHB-Bund forms): the bidder fills EFB-Preis 221 (surcharge costing) or 222 (end-sum costing), whichever matches its method; 223 (breakdown of unit prices) only on separate request, per the VHB guideline only from bidders in the narrower choice. Per bauprofessor.de the authority attaches 221-223 when the expected offer sum exceeds 50,000 EUR (secondary; VHB text not read). The forms do not become part of the contract and do not replace the Urkalkulation (form editions VHB-Bund 2008/2017, tender documents; search summaries 2026-12-13).
- Cost disclosure beyond tenders: construction clients may ask how a price was formed (billing wage, surcharge rates for overhead, risk and profit: bauprofessor.de); industrial buyers ask for open-book costing ("offene Kalkulation": all cost parts instead of the final price; purchasing lexicons); the LSP 1953 (cost-based price rules for public contracts) apply where a regulation prescribes them, the client has the right, or both parties agree (gesetze-im-internet.de; current validity not checked).
- So a tool that prices from sales prices and billing rates (surcharges baked in once) still needs cost data and surcharge rates for such customers.
- The costing behind the offer ("Urkalkulation") becomes the basis for change orders: [change-orders](change-orders.md).

## GAEB (German construction data exchange)

- GAEB DA XML phases: X81 bill of quantities without prices, X82 cost estimate with prices, X83 request for offer, X84 offer (bidder adds unit prices, unit price shares), X86 order, X31 quantity determination (with position assignment), X89 invoice (gaeb.de Fachdokumentation 3.3; search summary). Version 3.3 current.
- A tool that prices plan quantities for building trades meets the client's bill of quantities (X83 in, X84 out) rather than its own article list: positions are the client's, not the bidder's.

## Sources

it-daily.net "Schaltschrankbau 4.0" (read 2026-12-13); wago.com wiring robot; ecmag.com "Understanding labor units", "Laboring over columns", ecmweb.com estimating articles; simprogroup.com, capterra.com estimating roundups; zztakeoff.com, oncenter.com, stackct.com landscape takeoff; streit-software.de, bauprofessor.de Zuschlagskalkulation, EFB-Preis, Offenlegung der Kalkulation; VHB-Bund form 221/222 editions (muelheim-ruhr.de tender files); tacto.ai purchasing lexicon "offene Kalkulation"; gesetze-im-internet.de PreisLS; gaeb.de Fachdokumentation GAEB DA XML 3.3 (2021-05, 2023-01). Unless marked read: search summaries, 2026-12-13.
