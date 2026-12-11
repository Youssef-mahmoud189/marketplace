# Overview · how the taxonomy was built

## The problem

The LiveRamp Data Marketplace lists about a million audience segments from hundreds of providers. Each segment is a path in its
provider's own tree:

```
Life360 > Places > Dining > Quick Service > McDonald's > Frequent Visitor
PlaceIQ > Audiences > Restaurants > QSR > Visitors (Recent)
20/20Audiences > 12 > Intent > Consumer Electronics > Gaming Hardware > In-Market Buyers > USA > Last 15-Days > …
```

The same audience appears many times (once per ID type, channel or country), names mix the subject with boilerplate, brands,
relationships (*visitor*, *in-market*, *lapsed*) and attributes (recency, spend tier), and the marketplace's own categories
(*Brands*, *Intent*, *Purchase*, *Consumer*) are mixtures rather than subjects. This repository documents how every segment was
given one place in a shared hierarchy, and with how much measured accuracy.

## The hierarchy

| Level | Example | Count | Built in |
|---|---|---:|---|
| Topic | Restaurants & Dining | 17 | Stage 0 manuals + router baskets |
| Subtopic | `RD08` Quick Service & Fast Food | 225 | Stages 0–8 (`data_marketplace_claude`) |
| Concept | `RD08-C01` Burger chain customers | 1,808 | Stages C0–C6 (`data_marketplace_concepts`) |

Every subtopic has a general concept (`-C90`). Alongside the label each segment carries a relationship / signal (visited,
purchased, intent, interest, loyal, lapsed), facets (luxury, budget, business, family, frequent), attributes (chain, cuisine,
recency, spend tier) and an `is_negative` flag for non-customer audiences.

## The build, end to end

```
 catalog snapshot
       │
       ▼
 ┌──────────────── subtopic pipeline · one topic at a time (data_marketplace_claude) ──────────────────────────┐
 │ S0 manual & provisional labels → S1 cleaning & depth split → S2 pattern compression → S3 depth profiles →   │
 │ S4 per-provider clustering & term importance ─► ⏸ Skill 1 (normalization decisions, entity typing)          │
 │ → S5 normalization → S6 embeddings & k-means → S7 cluster profiles ─► ⏸ Skill 2 (cluster → subtopic map)    │
 │ → S8 wrapper (one row per segment) ─► ⏸ golden samples (blind labels) → S8.5 evaluation                     │
 └──────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
       │  pl_wrapper_<topic>
       ▼
 ┌──────────────── concept pipeline · one topic at a time, every subtopic (data_marketplace_concepts) ─────────┐
 │ C0 codebook → C1 "what" text & signal → C2 entity route (dictionary) → C3 clustering within each subtopic   │
 │ ─► ⏸ Skill 3 (cluster → concept map) → C4 assemble → C5 validate & golden samples → C6 publish & hints       │
 └──────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
       │  pl_* tables (manuals, dictionaries, overrides, rules, codebook, wrappers)
       ▼
 ┌──────────────── reference build (phase2_part1_build_references) ────────────────────────────────────────────┐
 │ rulebook (~1.44 M rows) · answer key (498,285 labels) · memory keys · rule reliability · replay check · similarity index    │
 │ · honest test · topic routing v4 → v5                                                                       │
 └──────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
       │  p2_rulebook, p2_ledger, p2_embeddings
       ▼
   monthly pipeline + categorizer skill → Skydeo-Data/marketplace-pipeline
```

## Who does what

The notebooks do everything that can be computed. Claude is used at three fixed pauses, each reading a **packet** the notebook
prepared and writing **decision tables** the next stage reads, so every decision is stored and re-playable:

| Pause | Reads | Writes |
|---|---|---|
| Skill 1 | candidate terms, unknown entities and depth views per provider (Stage 4) | normalization decisions per term (remove, to relationship, to attribute, topic-generic, keep), entity types |
| Skill 2 | cluster profiles and members (Stage 7) | cluster → subtopic map (map, map with overrides, pattern level, reroute), member rules, segment overrides |
| Skill 3 | concept cluster profiles and dictionary gaps (C3) | cluster → concept map, member rules, overrides, dictionary additions, new concepts above floors |

Golden samples are labelled blind by Claude and spot-checked by hand. Details: [Claude skills](10-claude-skills.md).

## How accuracy is measured

Every topic gets two golden samples. **Sample 1** is used to find and fix type-level errors (in-sample); **sample 2** is drawn after
the fixes and never tuned on (held-out, the honest number). Concepts get the same pair in C5. After all topics, the reference
build replays the whole rulebook with each provider hidden from its own evidence (leave-one-provider-out) to measure what the
rules can decide alone: **93.1 % topic accuracy at 32 % coverage, 93.7 % subtopic accuracy at 17 % coverage**. That test set the
monthly pipeline's rule: rules decide only where they are measured precise; everything else is reviewed. See
[evaluation](08-evaluation.md) and [references](11-references.md).

## Design rules that run through every stage

- **One notebook, any topic.** Per topic only two cells change (topic config and manual); tables carry the topic in their name;
  shared tables (manuals, term cache, entity dictionary, stage log) accumulate knowledge across topics.
- **Flag, don't delete.** Segments that belong elsewhere are flagged with a target topic and moved later; removed words are logged
  with their reason.
- **Work on patterns, label segments.** Statistics, packets and clustering run on compressed patterns; labels flow back to every
  segment through the stored maps.
- **Thresholds are fixed before looking at results** (Stage 4.1, 6.1) and every stage logs its metrics to `pl_stage_log`.
- **Over-split, then merge.** Clustering errs toward too many clusters; a reviewer merging is cheap, a mixed cluster is not.

## Pages

| Page | Stages |
|---|---|
| [01 · Data](01-data.md) | source tables, providers, variants |
| [02 · Topics](02-topics.md) | Stage 0 |
| [03 · Cleaning & patterns](03-cleaning-patterns.md) | Stages 1–2 |
| [04 · Profiling & feature importance](04-profiling-features.md) | Stages 3–4 |
| [05 · Normalization](05-normalization.md) | Stage 5 |
| [06 · Embeddings & clustering](06-embeddings-clustering.md) | Stages 6–7 (+ C3) |
| [07 · Mapping & wrapper](07-mapping-wrapper.md) | Stage 8 |
| [08 · Evaluation](08-evaluation.md) | golden samples, 8.4–8.5, C5 |
| [09 · Concepts](09-concepts.md) | C0–C6 |
| [10 · Claude skills](10-claude-skills.md) | Skills 1–3 |
| [11 · References](11-references.md) | the reference build |
| [Glossary](glossary.md) | |
