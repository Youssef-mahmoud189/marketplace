# marketplace · building the taxonomy

How every audience segment of the **LiveRamp Data Marketplace** was placed in one hierarchy,
**topic › subtopic › concept** (17 · 225 · 1,808), with the method, parameters and measured accuracy of each step.

This repository is the **method**: the notebooks that built the taxonomy and the reference tables, and a technical write-up of
each stage. The **production system** that keeps it current every month (pipeline package and categorizer skill) lives in
[`Skydeo-Data/marketplace-pipeline`](https://github.com/Skydeo-Data/marketplace-pipeline).

## In numbers

| | |
|---|---|
| Topics · subtopics · concepts | 17 · 225 · 1,808 |
| Segments labelled when the taxonomy was frozen (the answer key) | 498,285 |
| Rules and memory keys in the reference rulebook | ~1.44 M rows (`ref_2025_12_v1`) |
| Similarity index | 328,012 texts × 384 dimensions |
| Rules alone, leave-one-provider-out | 93.1 % topic accuracy at 32 % coverage · 93.7 % subtopic accuracy at 17 % coverage |

## How it was built

```
subtopic pipeline (Stages 0–8)  →  concept pipeline (C0–C6)  →  reference build  →  monthly pipeline (other repo)
```

1. **Subtopics**, one topic at a time: a manual of subtopics and rules; cleaning and pattern compression; profiles of how each
   provider builds its names; term importance from per-provider clustering; normalization decided by Claude (Skill 1);
   sentence embeddings and k-means; cluster profiles mapped to subtopics by Claude (Skill 2); a wrapper with one row per segment;
   accuracy on blind golden samples.
2. **Concepts**, one topic at a time and every subtopic in it: a codebook; the "what" of each segment split from its signal;
   a dictionary route for brands and places; clustering within each subtopic mapped by Claude (Skill 3); validation and publishing.
3. **References**: everything above turned into the tables the monthly run reads, checked by replaying Phase 1 and by an honest
   leave-one-provider-out test; the topic router rebuilt (v4 → v5).

## Repository

| Path | What |
|---|---|
| `notebooks/data_marketplace_claude.ipynb` | subtopic pipeline, Stages 0–8 (outputs kept) |
| `notebooks/data_marketplace_concepts.ipynb` | concept pipeline, Stages C0–C6 (outputs kept) |
| `notebooks/phase2_part1_build_references.ipynb` | reference build (this copy has no saved outputs; its results are in the `build` row of `p2_review`, see [docs/11](docs/11-references.md)) |
| `docs/` | one page per stage group, below |

## Documentation

| Page | Covers |
|---|---|
| [Overview](docs/00-overview.md) | the problem, the hierarchy, the build end to end, who does what, how accuracy is measured |
| [01 · Data](docs/01-data.md) | source tables, providers, ID-type and geography variants |
| [02 · Topics](docs/02-topics.md) | Stage 0: vocabulary profile, manual matcher, validation |
| [03 · Cleaning & patterns](docs/03-cleaning-patterns.md) | Stages 1–2 |
| [04 · Profiling & feature importance](docs/04-profiling-features.md) | Stages 3–4 and the Skill 1 packets |
| [05 · Normalization](docs/05-normalization.md) | Stage 5 and Loop A |
| [06 · Embeddings & clustering](docs/06-embeddings-clustering.md) | Stages 6–7, refresh round, concept clustering |
| [07 · Mapping & wrapper](docs/07-mapping-wrapper.md) | Stage 8 |
| [08 · Evaluation](docs/08-evaluation.md) | golden samples and results per topic |
| [09 · Concepts](docs/09-concepts.md) | Stages C0–C6 |
| [10 · Claude skills](docs/10-claude-skills.md) | Skills 1–3: packets in, decisions out |
| [11 · References](docs/11-references.md) | rulebook, answer key, similarity index, replay check, honest test, topic routing |
| [Glossary](docs/glossary.md) | |

## Running the notebooks

Colab with access to `youssef-test-project.marketplace_analysis` (read / write) and the marketplace source tables (read).
Each notebook starts with a setup cell and a config cell; per topic only the config and manual (or codebook) cells change.
The stage order, the pauses for Claude and the re-run rules are at the top of each notebook.
