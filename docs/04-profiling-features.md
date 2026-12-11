# 04 · Depth profiling and feature importance (Stages 3–4)

**Notebook:** `data_marketplace_claude.ipynb`, cells 3.1–3.5 and 4.1–4.8

These two stages produce **evidence for Skill 1**. They decide nothing; they measure, per provider, which parts of the names carry
meaning and which are packaging, so that Skill 1's normalization decisions rest on numbers rather than on reading names.

## Stage 3 · Depth profiling

### Why

Each provider builds names its own way. *Life360* keeps d0–d3 constant and puts restaurant names at d4+ with the relationship at
the leaf; *PlaceIQ* puts format headers at d2–d3 and recency at the leaf; *Skydeo* has three different roots at d0. A word's role
depends on where the provider puts it.

### 3.2 · Value profile (provider × depth × value)

| Measure | Meaning |
|---|---|
| `n_patterns`, `n_segments`, `share_in_depth` | how much the value is used, and its share of that depth |
| `n_topics` / `provider_topics` | in how many of **this provider's** topics the value appears in the whole month. High = boilerplate *or* relationship wording (Skill 1 tells them apart) |
| `n_positions` | at how many depths the provider uses the value (> 1 = position shift) |
| `n_providers` | how many providers use the same value (shared vocabulary vs provider-specific) |
| `top_subtopic`, `top_subtopic_share`, `n_subtopics` | how concentrated the value is in one provisional subtopic |

### 3.3 · Depth profile (provider × depth)

| Measure | Formula / meaning |
|---|---|
| `coverage` | share of the provider's patterns that have this depth |
| `distinct_values` | |
| `entropy_norm` | `−Σ pᵢ ln pᵢ / ln(n)` over the depth's values: 0 = one value, 1 = evenly spread |
| `singleton_share` | share of patterns whose value at this depth is unique. **High = entity-like depth** (chain, brand, place names) |
| `boilerplate_share` | share of patterns whose value appears in ≥ 3 of the provider's topics |
| `shifted_share` | share of patterns whose value also appears at another depth |
| `subtopic_concentration` vs `baseline` | pattern-weighted top-subtopic share of the depth's values, against the provider's largest subtopic share. Well above baseline = this depth carries subtopic signal |
| `top_values` | 8 most frequent values |

An **entity-like depth** is `singleton_share ≥ 0.5`, or `distinct_values ≥ 50` with `coverage ≥ 0.5`. Stage 4 looks for unknown
names there, and Stage 5 treats undecided words there as names.

Demographics: 22,954 value rows, 120 providers, 600 depth rows, 1,656 values repeated across ≥ 3 of a provider's topics, 1,295
values used at several depths. Entity-like leaves: *Hattrick Data* (2,524 distinct values in 2,769 patterns), *OAN* (95 %
singletons).

## Stage 4 · Per-provider clustering and term importance

### Why

The question for each word is two-sided: **does it drive how names group, and does it tell subtopics apart?** A word that drives
grouping without subtopic signal (*segmentation*, *b2b*, a provider's brand line) will pull Stage 6's clusters the wrong way and
should be removed or moved out of the text. A word with subtopic signal must survive. Stage 4 measures both, per provider, before
anything is normalized.

### Parameters (fixed in 4.1 before looking at results)

| Parameter | Value |
|---|---|
| Feature | `depth:token` (token regex `[a-z0-9]+(?:['+-][a-z0-9]+)*`, stopwords removed) |
| Minimum document frequency | a feature must occur in ≥ 3 of the provider's patterns |
| Providers clustered | ≥ 30 patterns and ≥ 2 varying features; smaller providers get relevance statistics only |
| k | `min(12, max(3, labels + 1), max(2, N // 5))` |
| Runs | 3 k-means runs per provider (seeds 0–2, `n_init = 5`), statistics averaged |
| Candidate thresholds | `SEP_MIN = 0.01`, `ETA_MIN = 0.10`, `REL_LOW = 0.10`, `DEPTH_SEP_MIN = 0.05`, cross-topic ≥ 3 topics and ≥ 10 % of patterns |
| Packet size | ≤ 250 rows per Skill 1 call, whole providers per batch |

Labels are the provisional subtopics; out-of-scope patterns get their own label `OUT:<rule>`. Router baskets skip Stage 4: they
reuse the subject topics' Skill 1 decisions, and the stage does not scale to ~150 k patterns.

### 4.3 · Measures per term

`X` is the provider's binary pattern × feature matrix, `p` the column means, `c` the cluster labels, `y` the provisional labels.

```
between-cluster separation of a feature    BSS_f = Σ_c n_c · (p_{c,f} − p_f)²
sep_share_f      = BSS_f / Σ_f BSS_f                     its share of the provider's total separation
cluster_eta2_f   = BSS_f / (N · p_f · (1 − p_f))          how strongly it splits the clusters (0..1)
relevance_at_depth_f  = η²(X_f ; y)                       same η², against the provisional subtopics
relevance_any_depth_t = η²(token present at any depth ; y)
```

Comparing `relevance_at_depth` with `relevance_any_depth` separates **term** bias from **position** bias: a token that is
meaningful somewhere else but not at this depth points to a provider that shifts positions.

### 4.4–4.5 · Topic relevance, cross-topic repetition, depth importance

- `relevance_topic`: the token's η² against the provisional labels pooled over **all** providers (tokens in ≥ 5 patterns): a word
  meaningful for the topic anywhere.
- `n_topics`: in how many of this provider's topics the token appears in the whole month.
- Per provider × depth: `depth_sep_share` (Σ `sep_share` of its features) and `depth_relevance` (separation-weighted relevance).
  A depth **affects but shouldn't** when `depth_sep_share ≥ 0.05` and `depth_relevance < 0.10`.

### 4.6 · Candidate terms

| Flag | Condition |
|---|---|
| `influential_low_relevance` | `sep_share ≥ 0.01` and `cluster_eta2 ≥ 0.10` and `relevance_at_depth < 0.10` |
| `depth_rule` | its depth affects but shouldn't, and the term is irrelevant there |
| `cross_topic` | in ≥ 3 of the provider's topics and ≥ 10 % of its patterns (boilerplate *or* relationship wording) |
| `position_shift` | used at ≥ 2 depths and `relevance_any_depth − relevance_at_depth ≥ 0.10` |

Terms already decided in the global cache (`pl_term_cache`, written by Skill 1 in earlier topics) are skipped, so later topics send
fewer terms.

### 4.7 · Unknown entities

Values at entity-like depths whose top provisional subtopic is generic or empty (the manual does not know them) and that are used
by ≥ 2 providers or in ≥ 3 segments. Skill 1 types them: in Restaurants a chain name *is* the subtopic signal, so *Los Bravos*
becomes a typed mask (*casual family dining chain*) or *local restaurant*, never a generic `{CHAIN}`.

### The Skill 1 packets

| Table | Content |
|---|---|
| `pl_skill1_packet_terms_<topic>` | candidate terms with flags, frequencies, separation, η² and relevance values, examples, batch id |
| `pl_skill1_packet_entities_<topic>` | unknown frequent entities with providers, depths, segment counts, an example |
| `pl_skill1_packet_depths_<topic>` | the depth view per provider (Stage 3 profile + depth importance) |

### Results

| Topic | Providers | Clustered | Term rows | Candidate terms | Batches | Unknown entities | Depths that affect but shouldn't |
|---|---:|---:|---:|---:|---:|---:|---:|
| Automotive | 91 | 68 | 7,260 | 1,727 | 8 | 316 | 60 |
| B2B & Business | 88 | 58 | 9,426 | 1,864 | 9 | 656 | 27 |
| CPG & Grocery | 86 | 58 | 12,639 | 2,351 | 10 | 1,082 | 26 |
| Demographics | 108 | 70 | 6,384 | 1,350 | 6 | 82 | 19 |
| Education | 86 | 19 | 1,278 | 612 | 3 | 131 | 11 |
| Finance & Insurance | 97 | 47 | 4,525 | 1,310 | 6 | 421 | 16 |
| Geography & Location | 42 | 23 | 7,112 | 1,452 | 4 | 1,918 | 17 |
| Healthcare & HCP | 82 | 31 | 3,362 | 658 | 3 | 180 | 11 |
| Interests & Lifestyle | 100 | 70 | 9,702 | 2,880 | 11 | 3,091 | 17 |
| Media, TV & Entertainment | 105 | 64 | 17,877 | 3,643 | 14 | 3,610 | 42 |
| Politics & Civic | 63 | 28 | 3,415 | 1,741 | 7 | 115 | 22 |
| Real Estate | 68 | 12 | 1,338 | 457 | 2 | 90 | 3 |
| Restaurants & Dining | 56 | 29 | 1,605 | 619 | 3 | 103 | 13 |
| Retail & Shopping | 90 | 55 | 6,554 | 2,087 | 9 | 813 | 20 |
| Sports | 62 | 33 | 2,230 | 878 | 4 | 62 | 20 |
| Technology & Computing | 89 | 35 | 4,325 | 2,195 | 7 | 135 | 23 |
| Travel | 86 | 45 | 2,558 | 920 | 4 | 269 | 15 |

Source: `pl_stage_log`, stage `stage4_importance`, latest run per topic.

## Outputs

| Table | One row per |
|---|---|
| `pl_s3_value_profile_<topic>` | provider × depth × value |
| `pl_s3_depth_profile_<topic>` | provider × depth |
| `pl_s4_term_stats_<topic>` | provider × depth × term, with every measure above and its flags |
| `pl_s4_depth_importance_<topic>` | provider × depth |
| `pl_s4_cluster_assign_<topic>` | pattern → cluster per run (audit) |
| `pl_skill1_packet_*_<topic>` | the three Skill 1 packets |
