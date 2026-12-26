---
title: Wiring lists, terminal diagrams, parts lists
description: Read when exporting wiring lists, cable lists, terminal diagrams or bills of materials from schematics - standards, row rules and columns of EPLAN, AutoCAD Electrical, Aucotec.
---

# Wiring lists, terminal diagrams, parts lists

Lists generated from circuit diagrams: which exist, what one row is, which columns tools use. Read 2026-12 from vendor help and free previews of the standards; standard texts are paid.

## Standards

- IEC 61082-1:2014, 9.3 Connection tables (contents and figure titles only): terminal-oriented table (Figure 93), table with remote end designations (94), connection-oriented table (95); common initial portion of designations may move into the table header (91). So a list per wire and a list per connection point are both standard forms.
- IEC 62027:2011, object lists incl. parts lists: "object list" = generic term, "parts list" = list tied to the product structure; parts lists of Class A and Class B with own column rules (5.5.2, 5.5.3). Meaning of the classes: not in the preview, _unverified_ (likely one row per occurrence / per type).
- IEC 60204-1:2016: chapter 17 reduced to "necessary documents"; Annex I is a table for customer and manufacturer to agree on type and scope of the documents (Siemens white paper). No fixed set of lists.
- Customer guidelines in Germany (public EPLAN guidelines of KIT and Hamburg Wasser) ask for terminal diagrams, cable overview and diagrams, and parts lists as part of the documentation, spare terminals included.

## What one row is

| List | EPLAN | AutoCAD Electrical |
|---|---|---|
| per wire | connection list | From/To |
| per device and connected wire (a wire counts at both ends) | device connection diagram | Component Wire List |
| per cable | cable overview | Cable Summary |
| per core | cable diagram | Cable From/To |
| per terminal | terminal diagram (direct targets), terminal-connection diagram (targets over several devices) | Terminal Numbers, Terminal Plan |
| per part, not summed | parts list | BOM `By TAG` |
| per article, summed | summarized parts list | BOM tallied; also grouped by installation/location |

- From or To: AutoCAD sorts by tag / wire number / wire sequence, with a manual override. A net with more than two components gives more rows.
- Quantity 0: EPLAN prints such parts unless a filter prevents it.
- Terminals in a BOM: AutoCAD sums the terminals of a strip into one entry with a quantity; option `List Terminal Numbers`.
- AutoCAD has a report of components without article (`Missing Bill of Material`) and filters From and To by location codes separately.

## Columns

- Electrician's list (EPLAN Smart Wiring): No., Source, Target (designation with connection point; the part equal to the source is left out), Designation, cross-section, Length, Color, Bundle, Chain, Routing track, Status.
- Wire machines (EPLAN "General wires parts list"): consecutive number, color, cross-section, full designation + connection point of both ends, length without unit, wire termination processing and routing direction at both ends, bundle number, connection number, routing track. Machine formats (Komax, Rittal, Schleuniger, Metzner, Steinhauer) are separate licensed interfaces.
- Terminal diagram (Aucotec Engineering Base): cables with type, cross-section, cores used on this sheet and in all; per terminal number, internal and external targets, core/wire, potential, bridges, back reference to the circuit diagram.
- Labels: Phoenix Contact PROJECT complete wants the wire marking data in a single Excel column (search summary); one row per wire end fits label printing.

## Output form

- EPLAN: project pages by forms, or files. Zuken E3.series: Excel, or additional sheets in the project (vendor page). Aucotec EB: terminal diagram sheet built anew at each opening.

## Sources

- EPLAN help: [report types](https://eplan.help/en-us/infoportal/content/Plattform/2.9/Content/htm/formgeneratorgui_k_auswertungstypen.htm), [function-related reports](https://www.eplan.help/en-us/infoportal/content/Plattform/2.9/Content/htm/formgeneratorgui_k_funktionsbezogen.htm), [overviews](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2.9/Content/htm/formgeneratorgui_k_auswertungsuebersicht.htm), [wire machine data](https://www.eplan.help/en-us/Infoportal/Content/Plattform/2026/Content/htm/productionwiringgui_k_start.htm), [Smart Wiring list](https://www.eplan.help/en-us/Infoportal/Content/ESW/2022/Content/htm/smartwiring_connection_list.htm)
- AutoCAD Electrical 2025: [schematic reports](https://help.autodesk.com/cloudhelp/2025/ENU/AutoCAD-Electrical/files/GUID-984D9F7F-80D5-44AD-BCFD-6EAE759E4220.htm), [report options](https://help.autodesk.com/cloudhelp/2025/ENU/AutoCAD-Electrical/files/GUID-CB4711E5-17A1-47AF-9489-4C4DF85CE303.htm), [Cable From/To fields](https://help.autodesk.com/cloudhelp/2025/ENU/AutoCAD-Electrical/files/GUID-E8E2665A-42C7-444F-BFED-EB227CC16FBD.htm)
- Aucotec EB guide (German): [Klemmenanschlussplan EVU](https://productguides.aucotec.com/Documentation/EBWebhelp/jkprrv-ezk_1WH-ttrupkgatznnq/using_eb/german_pdf/klemmenanschlussplan_evu.pdf)
- Previews: [IEC 61082-1](https://www.vde-verlag.de/iec-normen/preview-pdf/info_iec61082-1{ed3.0}b.pdf), [IEC 62027](https://www.vde-verlag.de/iec-normen/preview-pdf/info_iec62027{ed2.0}b.pdf)
- Guidelines: [KIT](https://www.pb.kit.edu/downloads/Dokumentation/MSR_EPLAN-Richtlinie_2026-05-07.pdf), [Hamburg Wasser](https://www.hamburgwasser.de/fileadmin/Redakteur/Downloads/vertragsbedingungen/ZTV/ztv-eplan.pdf)
