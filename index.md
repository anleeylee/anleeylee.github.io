---
layout: default
title: Anleey Lee — Estimating & Bioinformatics Tools
---

# Anleey Lee

**Developer of open-source desktop tools for estimating and bioinformatics** — Python CLI tooling around the [AsphaltCosts.com](https://asphaltcosts.com/) calculation engine (PDF/CAD quantity takeoff, specification checking, quote comparison, delivery-ticket reconciliation, audit-ready reports), TypeScript tooling around the [BoardFootCalc.net](https://boardfootcalc.net/) lumber calculator (cut-list optimization, tally auditing, cutting layouts, inventory, quote estimating), and local-first sequence analysis for [BioSyn](https://biosyn-inc.com/) (batch FASTA QC, GC%, molecular weight, pI).

## Featured project — Asphalt Desktop Intelligence

[**Asphalt Desktop Intelligence**](https://github.com/anleeylee/asphalt-desktop-intelligence) is a Python toolkit (scripts S01–S10) that turns plan PDFs, CAD drawings, specifications, contractor quotes, delivery tickets, supplier prices and site photos into **audit-ready asphalt estimates**.

- **Documentation site:** [anleeylee.github.io/asphalt-desktop-intelligence](https://anleeylee.github.io/asphalt-desktop-intelligence/) — architecture & per-script specifications
- **AsphaltCosts.com:** the deterministic calculation engine (area → compacted volume → net tons → order tons → truckloads → material cost)

## Standalone tools

Each business scenario ships as its own self-contained GitHub repository:

| Tool | What it does |
|---|---|
| [asphalt-pdf-plan-takeoff](https://github.com/anleeylee/asphalt-pdf-plan-takeoff) | Extract paving quantities (area, tons, truckloads) from civil plan PDFs |
| [asphalt-specification-checker](https://github.com/anleeylee/asphalt-specification-checker) | Structured specification requirements & plan/spec/bid conflict detection |
| [asphalt-quote-comparator](https://github.com/anleeylee/asphalt-quote-comparator) | Normalize contractor bids into comparable tables with $/SF, $/ton & scope flags |
| [asphalt-delivery-ticket-reconciler](https://github.com/anleeylee/asphalt-delivery-ticket-reconciler) | Reconcile asphalt delivery tickets against the estimate (CSV/PDF/photo) |
| [asphalt-supplier-quote-normalizer](https://github.com/anleeylee/asphalt-supplier-quote-normalizer) | Evidence-backed supplier material price datasets with validity windows |
| [asphalt-weather-compaction-planner](https://github.com/anleeylee/asphalt-weather-compaction-planner) | HMA cooling/compaction window planning from a lumped thermal model |
| [asphalt-field-photo-analyzer](https://github.com/anleeylee/asphalt-field-photo-analyzer) | Pavement distress screening (potholes, cracking, rutting) from site photos |
| [asphalt-estimate-report-builder](https://github.com/anleeylee/asphalt-estimate-report-builder) | Audit-ready estimate reports (JSON / Markdown / XLSX / PDF) |

[**asphaltcosts-calculators**](https://github.com/anleeylee/asphaltcosts-calculators) is the formula and reference repository behind [AsphaltCosts.com](https://asphaltcosts.com/) — tons, cubic yards, truckloads and material cost from area and thickness, with editable density and every calculator publishing its formula, sources and assumptions.

- **Live site:** [anleeylee.github.io/asphaltcosts-calculators](https://anleeylee.github.io/asphaltcosts-calculators/)

## Woodworking & lumber — BoardFootCalc

[**boardfootcalc-cut-list-optimizer**](https://github.com/anleeylee/boardfootcalc-cut-list-optimizer) (`bfc-optimize`) turns a woodworking cut list into an optimized, **lowest-waste lumber purchase plan** — TypeScript CLI with board matching, existing-inventory reuse, kerf-aware placement, cost/waste/board-count strategies and printable purchase lists.

- **Live site:** [anleeylee.github.io/boardfootcalc-cut-list-optimizer](https://anleeylee.github.io/boardfootcalc-cut-list-optimizer/)
- **Lumber math source:** [BoardFootCalc.net](https://boardfootcalc.net/) — board foot calculators and guides

[**lumber-tally-auditor**](https://github.com/anleeylee/lumber-tally-auditor) (`bfc-audit`) audits lumber yard tallies and invoices line-by-line against 8 billing profiles — catch rounding overcharges and export a printable PDF audit report.

[**board-cutting-optimizer**](https://github.com/anleeylee/board-cutting-optimizer) generates real 2D guillotine cutting layouts for every board — grain, kerf and defect aware, with SVG / PDF cutting sheets and CSV exports.

[**lumber-inventory-manager**](https://github.com/anleeylee/lumber-inventory-manager) is an offline-first SQLite lumber inventory with a full transaction ledger — natural-language search, project allocation, consumption and automatic offcut re-entry.

[**quote-project-estimator**](https://github.com/anleeylee/quote-project-estimator) estimates lumber quotes from a cut list — net, gross and charged board feet, 8 billing profiles, species price lists, markup, tax and a shareable HTML quote.

- Companion tools in the same family (sharing one lumber calculation engine): tally & invoice auditing, 2D board cutting layouts, offline lumber inventory and quote/project estimating

[**boardfootcalc-resources**](https://github.com/anleeylee/boardfootcalc-resources) is the resource hub for [Board Foot Calculator](https://boardfootcalc.net/) — browser-local board foot, lumber cost and cut-list calculators, hardwood/log/weight variants, formula guides and lumber size charts.

- **Live site:** [anleeylee.github.io/boardfootcalc-resources](https://anleeylee.github.io/boardfootcalc-resources/)

## Bioinformatics — BioSyn

[**biosyn-fasta-batch-analyzer**](https://github.com/anleeylee/biosyn-fasta-batch-analyzer) is a **local-first batch FASTA sequence analyzer** for DNA, RNA and protein — Python CLI that computes GC%, length, base/amino-acid composition, molecular weight, reverse complement and isoelectric point (pI) across hundreds of sequences in one run, with PASS / REVIEW / INVALID quality-control classification and CSV / XLSX / HTML report export. All computation stays offline.

- **Online counterpart:** [BioSyn FASTA sequence analyzer](https://biosyn-inc.com/tools/fasta-sequence-analyzer) — single-sequence web tool

[**biosyn-primer-batch-qc**](https://github.com/anleeylee/biosyn-primer-batch-qc) is a **batch primer QC tool** — Tm, GC%, hairpin and dimer detection for thousands of primers from CSV/XLSX, fully offline Python CLI.

[**biosyn-qpcr-csv-analyzer**](https://github.com/anleeylee/biosyn-qpcr-csv-analyzer) is a **qPCR CSV analyzer** — dCt/ddCt/fold change, replicate QC and standard curves from instrument exports, fully offline Python CLI.

[**biosyn-serial-dilution-planner**](https://github.com/anleeylee/biosyn-serial-dilution-planner) is a **serial dilution planner** — multi-tube dilution schemes with pipetting volumes and safety checks, XLSX/CSV export, fully offline Python tool.

[**biosyn-solution-preparation**](https://github.com/anleeylee/biosyn-solution-preparation) is a **batch solution preparation calculator** — molar, stock dilution, mass concentration and percentage modes with purity correction, fully offline Python tool.

[**biosyn-experiment-report-generator**](https://github.com/anleeylee/biosyn-experiment-report-generator) is an **experiment report generator** — import data, QC, statistics, figures and reproducible reports with provenance tracking, fully offline Python tool.

- Companion tools in the same family: multi-sequence alignment, primer design and genome feature analysis

[**biosyn-calculators**](https://github.com/anleeylee/biosyn-calculators) bundles 32 browser-local molecular biology calculators for [BioSyn](https://biosyn-inc.com/) — molarity, dilution, primer Tm, PCR, cell culture and cloning, each with published formulas and sources; nothing is uploaded to a server.

- **Live site:** [anleeylee.github.io/biosyn-calculators](https://anleeylee.github.io/biosyn-calculators/)

[**awesome-bioinformatics-tools**](https://github.com/anleeylee/awesome-bioinformatics-tools) is a curated bilingual awesome list of [BioSyn](https://biosyn-inc.com/) bioinformatics software, tools and resources across 45 categories — quality control, read trimming, error correction, assembly, alignment, variant calling, annotation, phylogenetics, metagenomics, primer design and databases, each entry linked and annotated.

## Party games — Pictionary word lists

[**pictionary-wordlist-generator**](https://github.com/anleeylee/pictionary-wordlist-generator) batch-generates **themed Pictionary word libraries** (JSON) from a small seed file — difficulty grading (easy / medium / hard), category balancing, brand & sensitive-word filtering and de-duplication for family-safe, drawable party-game prompts.

[**pictionary-wordlist-auditor**](https://github.com/anleeylee/pictionary-wordlist-auditor) audits themed word libraries for **quality and compliance** — in-library & cross-library de-duplication, trademark / brand-name scanning, sensitive-word filtering, length and difficulty validation, with an automatic audit log (JSON + Markdown) that keeps published word counts verifiable.

[**pictionary-page-generator**](https://github.com/anleeylee/pictionary-page-generator) batch-generates **SEO-ready themed Pictionary content pages** (HTML) from word-library JSON — keyword-optimized title/meta, canonical, Open Graph tags, JSON-LD schema (WebPage + FAQPage), generator embed block, internal cross-links between every theme page and an automatically rewritten sitemap.xml.

[**pictionary-seo-scanner**](https://github.com/anleeylee/pictionary-seo-scanner) crawls and audits a Pictionary word site's **SEO health** — on-page title / meta / canonical / Open Graph / JSON-LD completeness, broken-link (404) detection, sitemap-to-page consistency and robots.txt checks, with Markdown + JSON audit reports.

[**pictionary-keyword-tracker**](https://github.com/anleeylee/pictionary-keyword-tracker) mines **long-tail Pictionary keywords** ("pictionary words for X"), compares your pages against competitor pages and ranks the next word list / theme page to build — Markdown + JSON content plans, standard library only.

[**pictionary-gsc-monitor**](https://github.com/anleeylee/pictionary-gsc-monitor) monitors **Google Search Console coverage and traffic** — pulls clicks, impressions, queries and page indexing status, flags not-indexed pages and outputs a weekly Markdown + JSON report, standard library only.

[**pictionary-link-matrix**](https://github.com/anleeylee/pictionary-link-matrix) builds **anchor-text link-building material** for a Pictionary word site — GitHub README / GitHub Pages / Kaggle placement blocks and a cross-platform backlink matrix, with Markdown link hygiene enforced by design, standard library only.

[**pictionary-i18n-generator**](https://github.com/anleeylee/pictionary-i18n-generator) translates **word libraries and content pages into Spanish, German, French and Portuguese** — offline dictionary lookups, language-aware pages with complete hreflang alternate groups, canonical URLs and a hygiene verifier, standard library only.

- **Online game:** [Pictionary Word Generator](https://pictionarywordgenerators.com/) — 7,000+ free drawing prompts

[**pictionarywordgenerators-resources**](https://github.com/anleeylee/pictionarywordgenerators-resources) is the resource hub for [PictionaryWords Generator](https://pictionarywordgenerators.com/) — 7,000+ free drawing prompts across 24 themed lists, difficulty filters, a built-in timer and scoreboard, plus printables and guides.

- **Live site:** [anleeylee.github.io/pictionarywordgenerators-resources](https://anleeylee.github.io/pictionarywordgenerators-resources/)

## Japanese construction & DIY — SumaiTools

[**jp-japanese-unit-converter-cli**](https://github.com/anleeylee/jp-japanese-unit-converter-cli) converts Japanese building units in bulk — m²/tsubo area, shaku/ken and metric lengths with statutory constants, Python CLI for construction and DIY quantity work.

[**jp-diy-batch-estimator-cli**](https://github.com/anleeylee/jp-diy-batch-estimator-cli) batch-estimates Japanese renovation and DIY material quantities offline — area, tsubo, tile, flooring, wallpaper, mortar and lumber weight.

[**jp-material-cost-estimator-cli**](https://github.com/anleeylee/jp-material-cost-estimator-cli) builds offline Japanese estimate workbooks — material price snapshots, 47-prefecture labor rates and 10% consumption tax, every value carrying a provenance label.

[**jp-cut-stock-optimizer-cli**](https://github.com/anleeylee/jp-cut-stock-optimizer-cli) optimizes kerf-aware 1D cutting stock — FFD plus an exact reference solver, cut-list CSV/JSON input and SVG layout output.

[**jp-construction-data-auditor**](https://github.com/anleeylee/jp-construction-data-auditor-cli) audits construction calculator registries offline — schema, provenance, source resolution and archive checks, with a QA report per run.

[**jp-construction-calculator-datasets**](https://github.com/anleeylee/jp-construction-calculator-datasets) publishes the open datasets behind those calculators — labor rates, price snapshots, parameters, sources and specifications.

- **Online calculators:** [SumaiTools](https://sumaitools.com/) — Japanese construction & DIY calculation tools

[**sumaitools-calculators**](https://github.com/anleeylee/sumaitools-calculators) is the calculator directory behind [SumaiTools](https://sumaitools.com/) — Japanese construction & DIY estimates converted to retail buying units (25 kg cement bags, 20 kg gravel bags, 15 kg paint cans, 3×6 plywood sheets), every tool showing its formula, reference constants and FAQ.

- **Live site:** [anleeylee.github.io/sumaitools-calculators](https://anleeylee.github.io/sumaitools-calculators/)

[**sumaitools-site-constraints-notes**](https://github.com/anleeylee/sumaitools-site-constraints-notes) records the field constraints and retail-unit conversion notes behind [SumaiTools](https://sumaitools.com/) — saw kerf and straight-cut yield, wallpaper pattern repeat, the 350 kg kei-truck limit, and other between-theory-and-site factors that change material quantities.

## Concrete estimating — ConcreteSketch

[**concrete-batch-takeoff-cli**](https://github.com/anleeylee/concrete-batch-takeoff-cli) is an offline Python CLI for batch concrete takeoff — slabs, aprons, circles and signed cutouts with bag counts, separate ready-mix order rounding and CSV/JSON reports.

- **Live site:** [anleeylee.github.io/concrete-batch-takeoff-cli](https://anleeylee.github.io/concrete-batch-takeoff-cli/)

[**concrete-dispatch-planner-cli**](https://github.com/anleeylee/concrete-dispatch-planner-cli) is an offline Python CLI for multi-pour ready-mix dispatch — fill-first and even-split loads, short-load fees and truck timing, with CSV load tickets and a JSON summary.

- **Live site:** [anleeylee.github.io/concrete-dispatch-planner-cli](https://anleeylee.github.io/concrete-dispatch-planner-cli/)

[**concrete-rebar-cutlist-cli**](https://github.com/anleeylee/concrete-rebar-cutlist-cli) is an offline Python CLI for batch rebar grid schedules and kerf-aware stock cutting — nominal #3–#18 bar weights, FFD packing with saw kerf and offcut reuse, element schedules and cut-plan JSON.

- **Live site:** [anleeylee.github.io/concrete-rebar-cutlist-cli](https://anleeylee.github.io/concrete-rebar-cutlist-cli/)

[**concrete-demolition-haul-cli**](https://github.com/anleeylee/concrete-demolition-haul-cli) is an offline Python CLI for weight-limited demolition haul — solid and broken-concrete density presets, trips sized by the lower of payload and box capacity, balanced loads with per-trip volume/weight checks, and CSV/JSON haul manifests.

- **Live site:** [anleeylee.github.io/concrete-demolition-haul-cli](https://anleeylee.github.io/concrete-demolition-haul-cli/)

[**concrete-estimate-workbook-cli**](https://github.com/anleeylee/concrete-estimate-workbook-cli) is an offline Python CLI for multi-estimate concrete pricing — line-level material/labor/delivery items, configurable markup, per-line tax and deposit, retained provenance notes, CSV lines and grouped JSON totals.

- **Live site:** [anleeylee.github.io/concrete-estimate-workbook-cli](https://anleeylee.github.io/concrete-estimate-workbook-cli/)

[**concrete-polygon-takeoff-cli**](https://github.com/anleeylee/concrete-polygon-takeoff-cli) is an offline Python CLI for arbitrary-polygon concrete takeoff — shoelace area, centroid and self-intersection validation, signed add/subtract cutouts, waste, bag counts and separate order rounding, with project CSV/JSON output.

- **Live site:** [anleeylee.github.io/concrete-polygon-takeoff-cli](https://anleeylee.github.io/concrete-polygon-takeoff-cli/)

[**concrete-formwork-takeoff-cli**](https://github.com/anleeylee/concrete-formwork-takeoff-cli) is an offline Python CLI for batch formwork takeoff — walls, columns, beams and slab edges with opening/exclusion deductions, over-deduction validation, waste-adjusted contact area and plywood sheet equivalents, with project CSV/JSON output.

- **Live site:** [anleeylee.github.io/concrete-formwork-takeoff-cli](https://anleeylee.github.io/concrete-formwork-takeoff-cli/)

[**concrete-block-wall-takeoff-cli**](https://github.com/anleeylee/concrete-block-wall-takeoff-cli) is an offline Python CLI for multi-wall CMU takeoff — rectangular door/window openings, custom nominal block faces, bond-beam courses, block waste, filled core ratio, grout and 60/80 lb mortar bags, with project CSV/JSON output.

- **Live site:** [anleeylee.github.io/concrete-block-wall-takeoff-cli](https://anleeylee.github.io/concrete-block-wall-takeoff-cli/)

- **ConcreteSketch:** [Concrete Sketch](https://concretesketch.com/) — sketch the pour, get the order

[**concretesketch-calculators**](https://github.com/anleeylee/concretesketch-calculators) is the offline 2D calculator for [ConcreteSketch](https://concretesketch.com/) — sketch a slab or apron on a metric or imperial grid, then get cubic yards/metres, 40/60/80 lb bag counts, truckload splitting and a printable quote PDF, all in the browser with no signup.

- **Live site:** [anleeylee.github.io/concretesketch-calculators](https://anleeylee.github.io/concretesketch-calculators/)

## Construction calculator hub — Buildcalchub

[**buildcalchub-resources**](https://github.com/anleeylee/buildcalchub-resources) is the reference hub for [Buildcalchub](https://buildcalchub.net/) — 45 free construction calculators across 5 trades, each cluster under a documented editorial pipeline with a named editor and a published checklist; reference pricing cites ASTM, ACI, AASHTO and ICPI.

- **Live site:** [anleeylee.github.io/buildcalchub-resources](https://anleeylee.github.io/buildcalchub-resources/)

## Japanese gardening & landscaping — Inoue Zouen

[**inoue-zouen-garden-calculators**](https://github.com/anleeylee/inoue-zouen-garden-calculators) is the calculator guide for [Inoue Zouen](https://inoue-zouen.net/) — Japanese gardening and landscaping quantities in local retail units: garden area in tsubo, gravel 20 kg bags, turf sheet counts, planting spacing and pruning cost ranges, with A/B/C source-reliability grades.

- **Live site:** [anleeylee.github.io/inoue-zouen-garden-calculators](https://anleeylee.github.io/inoue-zouen-garden-calculators/)

## Japanese energy calculators — CleanMarketsWork

[**cleanmarketswork-energy-calculators**](https://github.com/anleeylee/cleanmarketswork-energy-calculators) gathers the free Japanese electricity, solar, battery and EV cost calculators at [CleanMarketsWork](https://cleanmarketswork.com/) — bills, PV yield, battery payback and charging cost shown as low/standard/high ranges, with published formulas, unit definitions and A/B/C source grades.

- **Live site:** [anleeylee.github.io/cleanmarketswork-energy-calculators](https://anleeylee.github.io/cleanmarketswork-energy-calculators/)

## Freight & logistics — LTLToolkit

[**ltl-freight-class-batch-cli**](https://github.com/anleeylee/ltl-freight-class-batch-cli) is an offline Python CLI for unlimited-row CSV batch LTL density and NMFC 13-tier freight class — metric conversion, pallet-adjusted dimensions and conditional Item 110 aggregates, with CSV/JSON audit reports and next-break scenarios.

- **Live site:** [anleeylee.github.io/ltl-freight-class-batch-cli](https://anleeylee.github.io/ltl-freight-class-batch-cli/)
- **LTLToolkit:** [LTLToolkit](https://ltltoolkit.com/) — interactive freight class calculator and [methodology](https://ltltoolkit.com/methodology/)

[**ltl-mixed-pallet-audit-cli**](https://github.com/anleeylee/ltl-mixed-pallet-audit-cli) is an offline Python CLI for batch NMFC Item 640 mixed-pallet audit — commodity weight shares, the 5% qualifying-class pallet-tare test, generic-BOL highest-class exposure compared with itemized rating, positive weight-discrepancy allocation to the highest-classed article, and packaging / BOL / packing-slip / pallet-weight evidence-gap reports, with CSV/JSON outputs.

- **Live site:** [anleeylee.github.io/ltl-mixed-pallet-audit-cli](https://anleeylee.github.io/ltl-mixed-pallet-audit-cli/)
- **LTLToolkit:** [mixed-pallet freight class calculator](https://ltltoolkit.com/tools/mixed-pallet-freight-class-calculator/) and [methodology](https://ltltoolkit.com/methodology/)

[**ltl-cylindrical-density-cli**](https://github.com/anleeylee/ltl-cylindrical-density-cli) is an offline Python CLI for batch drum, roll and pipe-bundle freight density — NMFC circumscribed-square D² × L billing cube, πr² method error comparison (circle/square area ratio π/4), metric inputs and palletized-rectangular handling-unit switching, with per-unit class and audit-ready CSV/JSON outputs.

- **Live site:** [anleeylee.github.io/ltl-cylindrical-density-cli](https://anleeylee.github.io/ltl-cylindrical-density-cli/)
- **LTLToolkit:** [cylindrical freight density calculator](https://ltltoolkit.com/tools/cylindrical-freight-density-calculator/) and [methodology](https://ltltoolkit.com/methodology/)

[**ltl-trailer-layout-cli**](https://github.com/anleeylee/ltl-trailer-layout-cli) is an offline Python CLI for multi-pallet, multi-type trailer floor planning — straight vs 90-degree rotated row comparison, stackable-unit pairing, occupied rows, linear feet, cube and weight-per-linear-foot, trailer overflow flags and configurable 10/12/14-foot review thresholds, with CSV/JSON outputs.

- **Live site:** [anleeylee.github.io/ltl-trailer-layout-cli](https://anleeylee.github.io/ltl-trailer-layout-cli/)
- **LTLToolkit:** [linear feet freight calculator](https://ltltoolkit.com/tools/linear-feet-freight-calculator/) and [methodology](https://ltltoolkit.com/methodology/)

[**ltl-reclass-invoice-audit-cli**](https://github.com/anleeylee/ltl-reclass-invoice-audit-cli) is an offline Python CLI for corrected-bill (reclass/reweigh) reconciliation — recompute density and class from terminal dimensions and weight, compare original versus rebilled charges by normalized charge code, separate measurement, classification and accessorial changes, generate a missing-evidence checklist and an editable Markdown dispute draft, with CSV/JSON outputs.

- **Live site:** [anleeylee.github.io/ltl-reclass-invoice-audit-cli](https://anleeylee.github.io/ltl-reclass-invoice-audit-cli/)
- **LTLToolkit:** [guide to avoiding reclass and reweigh fees](https://ltltoolkit.com/guides/avoid-ltl-reclass-reweigh-fees/) and [methodology](https://ltltoolkit.com/methodology/)

[**ltl-bol-document-generator-cli**](https://github.com/anleeylee/ltl-bol-document-generator-cli) is an offline Python CLI for batch LTL BOL and shipment-document generation — auditable Markdown/HTML bills of lading, per-unit unrounded-density class proof, mixed-pallet commodity, pallet-tare and Item 640 documentation sections, and a manifest CSV with review flags; standard library only, with CSV/JSON and document outputs.

- **Live site:** [anleeylee.github.io/ltl-bol-document-generator-cli](https://anleeylee.github.io/ltl-bol-document-generator-cli/)
- **LTLToolkit:** [Item 640 mixed pallet rule guide](https://ltltoolkit.com/guides/item-640-mixed-pallet-rule/) and [methodology](https://ltltoolkit.com/methodology/)

## Why these tools

Manual takeoff, estimating and sequence analysis is slow and error-prone — in asphalt paving (dimensions hide inside PDF plans and CAD drawings, requirements hide in long specification documents, delivery tickets rarely match the estimate), in woodworking (cut lists waste board, dealer tallies go unchecked), and in the lab (web tools handle one sequence at a time; hundreds of FASTA records cannot be pasted by hand). Every tool follows the same principles:

- **Deterministic math** — numbers come from a documented engine or standard library, never re-implemented ad hoc
- **Evidence-backed values** — every result carries source, method, confidence and verification state
- **No silent fixes** — low-confidence values and conflicts land in a review queue
- **Audit-ready** — every run records inputs, hashes, version and outputs
- **Privacy-first** — local files and sequences stay local; nothing is uploaded by default

## About

This GitHub Pages profile aggregates open-source projects by Anleey Lee. All projects are MIT-licensed planning tools — they estimate, they never approve construction.
