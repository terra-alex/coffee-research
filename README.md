# Coffee Research

A living knowledge base on coffee **species and varietals** — their botany, taxonomy,
flavour, and history — plus a tracker for **where and how to buy** the rarer ones.

This repository is an **Obsidian vault**. Open the folder in
[Obsidian](https://obsidian.md) and start at **`Coffee Research.md`** (the map of
content). Notes are cross-linked with `[[wikilinks]]`, tagged (`#coffee/...`), and use
callouts — all of which render best in Obsidian.

## Layout

```
Coffee Research.md   Home / map of content (MOC) — start here in Obsidian.
Taxonomy.md          Coffea family tree, the 2006 Excelsa reclassification, share myths.
species/             One note per species/varietal (Arabica, Liberica, Eugenioides, …).
suppliers/           Where to buy, by region (UK Suppliers, Indonesia Suppliers).
notes/               Cross-cutting notes (Brewing and Processing, glossary).
data/                Structured, queryable data that changes over time:
                       species.csv     one row per species — quick comparison
                       suppliers.csv   one row per offering — status + last_verified
sources/             Raw research archives (e.g. exported AI chats) kept verbatim.
```

## Conventions

- **`[[wikilinks]]`** connect notes; **external URLs** use standard Markdown links.
- **Species notes** carry frontmatter (`scientific_name`, `aliases`, `tags`,
  `last_updated`) so they're queryable/Dataview-friendly.
- **`data/*.csv` is the source of truth** for anything time-sensitive (stock, links,
  prices); notes are the human-readable layer.
- **Dates are absolute** (`2026-06-30`).
- When research conflicts (e.g. the "7% Excelsa" myth), record *both* the claim and the
  correction — see `Taxonomy.md`.

## Status of the data

Initial seed compiled 2026-06-30 from a research conversation focused on **UK and
Indonesia** online availability of Liberica, Excelsa, and rare species. Supplier links
and stock were reported by an AI assistant and are **not yet independently verified** —
treat `status: unverified` rows as leads, not confirmations. See `sources/` for the raw
transcript.
