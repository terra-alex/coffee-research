---
title: Coffee Research
aliases:
  - Home
  - Coffee MOC
  - Index
tags:
  - moc
  - coffee
updated: 2026-07-01
---

# Coffee Research

A living knowledge base on coffee **species and varietals** — their botany, taxonomy,
flavour, and history — plus a tracker for **where and how to buy** the rarer ones. This
is the map of content (MOC); start here.

> [!info] Scope & intent
> Accumulate research *over time*: as understanding evolves (taxonomy revisions, new
> species reaching the specialty market) and as availability changes (roasters rotate
> stock), notes get updated rather than rewritten.

> [!warning] Verification status
> The initial seed (2026-06-30) came from an AI research conversation focused on **UK and
> Indonesia** availability of Liberica, Excelsa, and rare species. Supplier links and
> stock are **not yet independently verified** — treat `status: unverified` rows as
> leads, not confirmations. Raw transcript: [[Gemini - Liberica Excelsa Rare Species (2026-06-29)]].

## Species

### The Big Four
- [[Arabica]] — *Coffea arabica*. Dominant; a hybrid of [[Eugenioides]] × [[Robusta]].
- [[Robusta]] — *Coffea canephora*. Second most grown; [[Conilon]] is a variety.
- [[Liberica]] — *Coffea liberica*. Large beans; "Barako" in the Philippines.
- [[Excelsa]] — *Coffea liberica* var. *dewevrei*. Reclassified under Liberica in 2006.

### Rare / specialty
- [[Eugenioides]] — genetic "mother" of Arabica; intensely sweet.
- [[Racemosa]] — southern Africa; nearly caffeine-free.
- [[Stenophylla]] — West Africa; rediscovered 2021; heat-tolerant.
- [[Conilon]] — Brazilian sister variety of Robusta.
- [[Congusta]] — *congensis* × Robusta hybrid; sold by Carte Noire.
- [[LibEx]] — Liberica × Excelsa hybrid (*Coffea × libex*); research stage.

### Wild / research
- [[Congensis]] — Central African wild species; parent of Congusta.
- [[Brevipes]] — wild West/Central African species studied for beverage quality.

## Reference
- [[Taxonomy]] — the *Coffea* family tree (133 species), the 2006 Excelsa
  reclassification, the Congusta hybrid, and the production-share myth.
- [[Brewing and Processing]] — brewing by species, processing methods, glossary.
- [[Brewing Science]] — extraction theory (percolation vs immersion, and more over time).
- [[References]] — Kew POWO genus list, peer-reviewed papers, producer/project sites.

## Where to buy
- [[UK Suppliers]] — Liberica, Excelsa, and rare-species sources that ship to the UK.
- [[Indonesia Suppliers]] — Eugenioides & Conilon via Tokopedia / Shopee.
- [[International Suppliers]] — US (Excelsa Coffee Company) and France (Carte Noire Congusta).
- `data/suppliers.csv` — structured, queryable source of truth (status + `last_verified`).
- `data/species.csv` — quick comparison table.

## Conventions
- Species notes carry frontmatter (`scientific_name`, `aliases`, `tags`, `last_updated`).
- `data/*.csv` is the source of truth for anything time-sensitive (stock, links, prices);
  notes are the human-readable layer.
- Dates are absolute (`2026-06-30`).
- When research conflicts (e.g. the "7% Excelsa" myth), record *both* claim and
  correction — see [[Taxonomy]].

## Tags
#coffee/species · #coffee/suppliers · #coffee/taxonomy
