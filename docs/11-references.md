# 11 · The reference build (Phase 2 · Part 1)

**Notebook:** `phase2_part1_build_references.ipynb` · **Build:** `ref_2025_12_v1`, 10 Nov 2026, source month 2025-12 ·
**Log:** the `build` row in `p2_review`

## Why

Phase 1 produced labels and a large body of decisions, spread over per-topic tables and two notebooks. A new month brings new
segments. Part 1 gathers **everything Phase 1 learned** into four tables in one format, so a new segment can be checked against all
of it at once, and measures how much each piece can be trusted.

| Output | What it is |
|---|---|
| `p2_rulebook` | **The reference rules table.** Every rule and decision from both notebooks and every Claude skill, plus memory keys learned from the labelled segments, each with its measured reliability |
| `p2_ledger` | **The answer key.** One row per labelled segment: topic, subtopic, concept, facets, signal, and the normalized texts the rules and keys use |
| `p2_embeddings` | **The similarity index.** One vector per distinct concept text |
| `p2_review` | Work log: one `build` row per run; the monthly routing and the skill add theirs |

## 0 · The same functions, copied verbatim

New segments must be normalized **exactly** as the labelled ones were, or no key will match. Section 0.2 copies the Phase 1
functions verbatim: the shared normalization (`strip_id`, `norm`, `norm_pattern`), the Stage 0.5 matcher (`compile_manual`,
`_levels`, `label`, `relationships`), the concept text (`concept_text_of`, C1.1) and the adjudication leaf key (Stage 8.2). If one of
those cells changes, the copy is updated and `REF_VERSION` bumped. Manuals and configs are rebuilt from `pl_manual_source` and
`pl_config_source` (730 manual rows, fingerprinted), not from the notebooks.

Section 1 (preflight) stops if the published state is not clean or a registered topic lacks its manual, topic config or concept
config.

## 2 · The rulebook

Every rule and decision becomes one row. `key_type` says what it is; **`match_method`** says how Phase 1 matched it, so the
rulebook matches it the same way:

| `match_method` | How | Used for |
|---|---|---|
| `manual` | `\b(?:…)\b` on normalized levels (level scope = any level, path scope = the joined path), exclude on the same text | manual subtopics, out of scope, guards, relationships, router |
| `regex_i_raw` | `re.search(pattern, raw name, re.I)` (C2 / C4) | concept rules and hints, Skill 3 rules and overrides, facet rules |
| `regex_raw` | case-sensitive regex on the raw name (Stage 8 `REGEXP_CONTAINS`) | Skill 2 segment overrides, gazetteer rows |
| `canon_tokens` | any / all / none tokens of the Stage 5 canon text, inside the rule's own topic | Skill 2 member rules |
| `leaf_exact` | the Stage 8.2 adjudication leaf key | Claude leaf adjudications |
| `norm_phrase` | whole-phrase match on normalized text | entity dictionary, brand gazetteer, domain keywords |

Settings rows (topic and concept configs, subtopic routes, the signal map, concept definitions, normalization terms) have no match
method; they are carried for the monthly pipeline. Every regex must compile in Python, as Phase 1 compiled it.

## 3 · The answer key

`p2_ledger`: **498,285** labelled segments with their final labels and the texts computed by the Phase 1 functions. Where Phase 1
left a segment in two topics (a segment routed out of a topic and still in that topic's snapshot), one row is kept by: applied move
target → specific concept over General → the Phase 1 classifier's topic → higher confidence; the other copy stays in `alt_*` columns.
The ledger is never rebuilt once the monthly pipeline has added rows.

## 4 · Memory keys

What the labelled segments themselves teach, **with no provider in the key**:

| Key | What |
|---|---|
| `path_prefix` | the branch a segment hangs under (normalized levels, depth 1 … n−1) |
| `path_suffix` | its own name with up to 2 parents |
| `embed_norm` | its exact concept text (the concept pipeline's clustering key) |

Each key stores its topic / subtopic / concept distribution counted over **distinct audiences** (distinct normalized paths), so
MAID / HEM / CTV copies count once. 1,317,773 keys; thresholds are applied at routing time, not here.

## 5 · How reliable is each rule?

Rules were written for segments **already inside their topic**; run on the whole catalog, many fire far outside it. Section 5 runs
every rule that can point a segment somewhere, with its own match method, over a sample of labelled segments from **all** topics,
and stores per rule: hits, providers, topics, `precision_topic` / `_subtopic` / `_concept`, and where its hits really ended up.

| Key type | Rules | Fired in the sample | Median topic precision | ≥ 90 % precise |
|---|---:|---:|---:|---:|
| `adjudicated_leaf` | 11,691 | 2,768 | 0.83 | 109 |
| `concept_rule` | 3,556 | 3,312 | 0.47 | 593 |
| `brand` (gazetteer) | 2,143 | 1,189 | 1.00 | 157 |
| `segment_override` | 1,444 | 954 | 0.94 | 307 |
| `entity` | 1,197 | 826 | 0.83 | 167 |
| `domain_keyword` | 350 | 323 | 0.76 | 87 |
| `member_rule` (Skill 2) | 333 | 294 | 1.00 | 237 |
| `manual_subtopic` | 248 | 234 | 0.53 | 33 |
| `concept_hint` | 247 | 233 | 0.74 | 67 |
| `concept_member_rule` | 196 | 180 | 0.30 | 13 |
| `manual_out_of_scope` | 110 | 109 | 0.78 | 30 |
| `router_rule` | 30 | 30 | 0.64 | 7 |

This table is why the monthly routing lets a rule decide alone only with a proven record: a concept rule is reliable inside its
subtopic and unreliable as a topic router (median 0.47), while segment overrides and the gazetteer, written by Skill 2 on reviewed
evidence, stay reliable wherever they fire. Member rules match the Stage 5 canon text, which exists only inside their own topic, so
they are measured there.

## 6 · Replay check

The rulebook must behave exactly like the notebooks: per topic, the Stage 0.5 matcher built from **rulebook rows** must give the
same labels as the one built from the notebook's manual (expected 100 %), and concept rules re-run in C2 order must return the
published concept for segments a codebook rule decided (expected ~100 %; later moves explain a few).

## 7 · Similarity index

One vector per distinct `embed_norm` (328,012 × 384, all-MiniLM-L6-v2, unit length so cosine = dot product). Resumable: texts
already stored for the model are skipped.

## 8 · Leave-one-provider-out test

For each segment, its own provider's contribution is removed from every path key, and the deepest key still **pure (≥ 95 %, ≥ 5
audiences)** decides: the situation of a provider never seen before.

| | Accuracy | Coverage |
|---|---:|---:|
| Topic | **93.1 %** | 32.4 % |
| Subtopic | **93.7 %** | 17.3 % |

## 9 · Topic routing (v4 → v5)

The starting topics came from the **v4 header maps**, which read the path top-down and stopped at the first header they knew. Frames
(*interest, tv, us, brand, purchase*) beat the real subject deeper in the path, and 23.7 % of December segments ended in Other.

| Step | What it does |
|---|---|
| 9.1 Node analysis | every normalized level text (`node`, ≥ 2 audiences) and word (`node_word`, ≥ 3) with its topic distribution and position; the reading order (leaf-first vs header-first) scored with each provider left out |
| 9.2 v4 report card | every v4 entry scored against the final labels: **keep** (≥ 90 %, ≥ 10 audiences) · **demote** (60–90 %, support only) · **drop** (< 60 %, or a basket target) · too rare |
| 9.3 Others analysis | why each of the 155,750 Others is Other: `kept_on_purpose`, `reviewed_rule`, `one_topic`, `conflict`, `no_evidence` |
| 9.4a v5 maps | anchors, nodes, kept v4 entries, support, words, frames; stored in `pl_config_source` (`v5_taxonomy`) |
| 9.4b Neighbours | nearest labelled texts **from other providers only** confirm or find a topic |
| 9.5 Close | v5.1 and the build row |

**v5.1:** 8 anchors · 3,228 nodes · 97 v4 entries · 34 supporting · 2,191 words · 287 frames. Decision rule: strong evidence (anchor,
path key, node, v4) on **one** topic decides; on several it is a conflict for review; words decide only when nothing stronger
exists and they agree. The one map fix the golden sample found: *usa* moved to the frames (its 91 % in the report card came from one
provider).

**Neighbour rules** (chosen on a grid, the most generous cell reaching ≥ 93 %): no other evidence → accept when ≥ 80 % of the
neighbours agree at similarity ≥ 0.8 (93.2 %); confirm a word-only decision at ≥ 60 % / ≥ 0.6 (96.1 %); conflicts and
strong-vs-neighbour disagreements go to review.

| Test | Result |
|---|---|
| Labelled segments, provider left out | v5 places 77 % automatically at **97.4 %** accuracy (v4 baseline 63.8 %) |
| Golden sample of 2,000 Others | 95.4 % correct, 2.7 % defensible, 2.0 % wrong (strong tier 91 %, neighbours 94 %, medium confirmed 96.4 %, reviewed 97.6 %) |
| December Others (155,750) | 89,973 placed · 16,698 to review · 45,020 no evidence · 4,059 kept on purpose |
| Dec 2025 Other share | 23.7 % before → 10.0 % after v5 → 7.5 % after review |

Two routing-logic fixes were handed to the monthly pipeline: a header node must not decide against a leaf that points elsewhere
(*Datasys > cpg > shopping & retail > toys*), and topic routing may use only Other-basket overrides and adjudicated leaves, not other
topics' segment overrides.

## What the monthly pipeline starts from

498,285 labelled segments unchanged, 159,386 added (unlabelled) December segments, and 3,636 December segments in neither the
ledger nor the Others, treated as added. From there the routing decides what its rules are sure of, and the rest goes to the skill
queue ([page 10](10-claude-skills.md#after-the-build-the-categorizer-skill)).
