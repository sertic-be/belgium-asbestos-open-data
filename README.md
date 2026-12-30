# Belgium Asbestos Survey, Removal, Municipal Waste & Regulatory Benchmarks (2027)

Structured, trilingual (EN / FR / NL) open benchmark dataset covering asbestos compliance, indicative market costs, statutory fees, regional subsidies, municipal recycling park disposal rules across 15 Belgian waste operators (intercommunales), and federal/regional legal deadlines in Belgium from 2025 to 2040.

- **Publisher**: Sertic (Hebora, VAT BE0801683521, online asbestos scoping platform in Belgium)
- **Canonical Page**: https://www.sertic.be/actualites/barometre-prix-amiante-belgique-2027
- **Contact**: info@sertic.be
- **License**: Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Version**: 2027.1.0 (published 2026-12-29)
- **Geographic Coverage**: Belgium (Flanders, Brussels-Capital Region, Wallonia)
- **Temporal Coverage**: 2025-02-03 to 2040-01-01 (primary pricing & rules snapshot: 2026-2027)

## Files Included

1. **`sertic-belgium-asbestos-benchmarks-2027.csv`** (19 rows): Indicative 2027 visual asbestos survey and OVAM *asbestattest* prices (EUR 429 to EUR 650 incl. 21% VAT, 1 FPS Group 6 lab test included), additional lab sample (EUR 69 incl. VAT), statutory OVAM fee (EUR 59 since 3 Feb 2025), pre-work destructive survey scales, professional removal benchmarks (from EUR 30 excl. VAT/m2, EUR 750 minimum), and active 2027 subsidies (Mijn VerbouwPremie +EUR 8/m2 for income categories 3 and 4, Fluvius EUR 12/m2 with solar through 2029).
2. **`sertic-belgium-asbestos-intercommunales-2027.csv`** (15 rows): Doorstep sheet-bag fees, 10 m3 container fees, recycling park acceptance (`true`/`false`), household quotas, and 2026-2027 operational notes across 15 Belgian waste operators: IGEAN, IVAGO, IVBO, EcoWerf, IVAREM, IMOG, Limburg.net, MIWA, MIROM (Flanders), Bruxelles-Proprete / Net Brussel (0 kg accepted at Brussels Recyparks), Tibi, Intradel, BEP Environnement, Hygea, and in BW (Wallonia).
3. **`sertic-belgium-asbestos-milestones-2025-2040.csv`** (11 rows): Key federal (FPS Employment / SPF Emploi / FOD WASO) and regional (OVAM, Vlaanderen, Fluvius) asbestos legal deadlines from February 2025 to January 2040, including the 31 December 2026 / 1 January 2027 Flemish VME common-parts *asbestattest* mandate, the 21 December 2027 electron microscopy shift, and the 21 December 2029 occupational exposure limit reduction (0.01 to 0.002 fibre/cm3).
4. **`sertic-belgium-asbestos-benchmarks-2027.json`**: Unified machine-readable JSON snapshot.
5. **`datapackage.json`**: Frictionless Tabular Data Package descriptor with full column schemas.

## Methodology & Official Sources

All regulatory obligations, statutory fees, and municipal waste rules are cross-checked against primary Belgian public authorities:
- **OVAM / Vlaanderen**: https://www.vlaanderen.be/asbestattest and https://ovam.vlaanderen.be/asbestattest-voor-gemeenschappelijke-delen
- **FPS Employment (SPF Emploi / FOD WASO)**: Code on Well-being at Work, Book VI, Title 3 (Royal Decree of 19 December 2025)
- **Brussels Environment / Bruxelles-Proprete (ARP-GAN)**: https://environnement.brussels
- **SPW Environnement (Wallonia)**: https://environnement.wallonie.be
- **Sertic no-markup benchmark schedules**: https://www.sertic.be/tarifs (0% platform markup; final binding prices are always confirmed in writing by independent accredited professionals).

## Suggested Citation (CC BY 4.0)

> Sertic (Hebora). (2026). *Belgium Asbestos Survey, Removal, Municipal Waste & Regulatory Benchmarks (2027)* (Version 2027.1.0) [Data set]. Sertic. https://www.sertic.be/actualites/barometre-prix-amiante-belgique-2027
