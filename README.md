# Robot Vacuum Physical Fit & Clearance Dataset (15 Models)

Open, citation-backed CSV and JSON dataset of manufacturer-published physical constraints for 15 robot vacuums, curated and maintained by **[Home Gear Verdict](https://homegearverdict.com/)**.

Every measurement records its source tier (manufacturer user manual, official US spec sheet, or independent benchmark) rather than unverified marketing claims. Missing specs stay explicitly marked rather than estimated.

- **Interactive Fit Tool:** [Robot Vacuum Fit Checker](https://homegearverdict.com/generated-articles/robot-vacuum-fit-checker.html)
- **Live Price & Drop Tracker:** [Floor-Care Deals Radar](https://homegearverdict.com/deals/)
- **Editorial Methodology:** [Source Tiers & Verification Standards](https://homegearverdict.com/editorial-methodology.html)

## Dataset Files

- `data/model-constraints.csv` — flat tabular export for spreadsheets, Pandas, and SQL.
- `data/model-constraints.json` — structured records with ASINs, source URLs, exact manufacturer quotes, and units.

## Summary Comparison (15 Tracked Models)

| Model | Body Height | Max Threshold Climb | Dock Footprint | Rug / Carpet Limit | Mop Lift | Hot-Water Wash |
| --- | --- | --- | --- | --- | --- | --- |
| None | Not published | 20 mm | 440 x 298 x 452 mm | Not published | Not published | Not published |
| None | 98 mm | Not published | 45.5 x 34 x 59.1 cm | Not published | Not published | Not published |
| None | 93.6 mm | 13 mm | Not published | Not published | Not published | Not published |
| None | 98 mm | 22 mm | 350 x 477 x 533 mm | 10 mm | 18 mm | 40-75 °C |
| None | 93.6 mm | Not published | Not published | Not published | Not published | Not published |
| None | Not published | 20 mm | Not published | Not published | Not published | 40-75 °C |
| None | Not published | 20 mm | 338 x 459 x 500 mm | 10 mm | 10 mm | 40-75 °C |
| None | Not published | Not published | 330 x 289 x 460 mm | Not published | Not published | Not published |
| None | 72 mm (2.85 in) | 16 mm (0.63 in) | Not published | Not published | Not applicable | Not applicable |
| None | Not published | 20 mm | 365 x 480 x 460 mm | 18 mm | 12 mm | Not published |
| None | Not published | 20 mm | 8.3 x 7.0 x 10.2 inches | Not published | 8 mm | Not published |
| None | Not published | 20 mm | 8.3 x 7.0 x 10.2 inches (212*178*259mm) | Not published | Not published | Not published |
| None | Not published | 30 mm (3 cm) standard; 40 mm (4 cm) double-layer | Not published | Not published | Not published | 75 °C |
| None | Not published | 20 mm | Not published | Not published | 10 mm | Not published |
| None | 80 mm (7.98 cm) | 40 mm (1.57 in) | 381*475*488 mm | Not published | 22 mm | 80 °C |

## Data Verification & Source Tiers

- **Tier A (Manufacturer Manuals):** Official printed/PDF user manuals and placement instructions.
- **Tier B (Official US Spec Pages):** Manufacturer product pages and knowledge-base service sheets.
- **Tier C (Cited Independent Reports):** Published third-party test conditions dated in `data/model-constraints.json`.

Original research summaries and dataset compiled by [Home Gear Verdict](https://homegearverdict.com/). Licensed under [CC BY 4.0](LICENSE).
