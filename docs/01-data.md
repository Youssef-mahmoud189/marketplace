# 01 · Data

## Source

Phase 1 reads one table, `youssef-test-project.marketplace_analysis.marketplace_categorized_3m`: three monthly snapshots of the
LiveRamp Data Marketplace catalog with a first, coarse topic from an earlier rule set (the *v4 header map*).

| Snapshot | Segments | Providers | Mean path depth | Max depth |
|---|---:|---:|---:|---:|
| 2025-01 | 526,655 | 170 | 4.89 | 12 |
| 2025-06 | 564,671 | 178 | 4.92 | 12 |
| **2025-12** (the build month) | **657,671** | **195** | 4.93 | 12 |

The taxonomy was built on **December 2025**. The other two months are used for cross-month checks and the trend work, not here.

### Columns used

| Column | Use |
|---|---|
| `Report_Month` | snapshot filter |
| `segment_id` | key; every label is stored per segment |
| `provider` | the data provider (marketplace seller) |
| `segment_name` | the full path, levels separated by `>` |
| `level_2` … `level_7`, `leaf`, `path_depth` | the path split into levels |
| `topic` (+ `topic_rule`, `v4_*`) | the starting topic from the v4 header map: which basket a segment enters Stage 0 in |

## The starting topics (v4)

The v4 map put every December segment into one of 23 categories. Seventeen are **subjects** and became the taxonomy's topics.
Six are **baskets** that describe how data was collected or sold, not what the audience is, and had to be routed to subjects:

| v4 category | Segments | Share | Kind |
|---|---:|---:|---|
| Other | 151,781 | 23.1 % | basket |
| Media, TV & Entertainment | 84,297 | 12.8 % | subject |
| Geography & Location | 58,087 | 8.8 % | subject |
| CPG & Grocery | 54,340 | 8.3 % | subject |
| Interests & Lifestyle | 37,745 | 5.7 % | subject |
| Industry & Firmographics | 32,238 | 4.9 % | basket |
| Automotive | 31,368 | 4.8 % | subject |
| B2B & Business | 27,221 | 4.1 % | subject |
| Demographics | 21,154 | 3.2 % | subject |
| Retail & Shopping | 18,070 | 2.7 % | subject |
| Consumer | 16,602 | 2.5 % | basket |
| Brands & Brand Affinity | 15,816 | 2.4 % | basket |
| Technology & Computing | 15,691 | 2.4 % | subject |
| Politics & Civic | 14,096 | 2.1 % | subject |
| Purchase & Transactional | 13,544 | 2.1 % | basket |
| Finance & Insurance | 12,436 | 1.9 % | subject |
| Intent / In-Market | 10,576 | 1.6 % | basket |
| Healthcare & HCP | 10,377 | 1.6 % | subject |
| Travel | 9,887 | 1.5 % | subject |
| Sports | 8,640 | 1.3 % | subject |
| Restaurants & Dining | 7,023 | 1.1 % | subject |
| Education | 3,409 | 0.5 % | subject |
| Real Estate | 3,273 | 0.5 % | subject |

The v4 topic is only a starting point: every topic's Stage 0 flags segments that belong elsewhere, and later topics receive
them (`routed_from`). The per-topic segment counts in the stage pages therefore include segments routed in from other topics.

## What a segment name looks like

```
OnAudience > Xandr Cookies > Demography > Demographic Global > Age > 25-34
Start.io > Demographics > Gender > Female                           (9 copies: one per ID type and channel)
Skydeo > B2B > Married > No                                          (a non-customer audience: leaf flag "No")
Hattrick Data > B2B > Employment > Unemployed
**AlarisRetail > Restaurants > Fast Food & Drive-n Restaurant > Visit Most Last 30Day-Mcdonald's
```

Four kinds of noise sit on top of the meaning, and the pipeline removes them in this order:

| Noise | Examples | Removed in |
|---|---|---|
| **ID type and channel** | `Cookies`, `MAIDs`, `HEM SHA256`, `(Web)`, `(Android)`, `Xandr`, `Optimized for CTV` | Stage 1 (levels and tokens), Stage 2 (copies merged into one pattern) |
| **Geography wrappers** in the first levels | `US`, `CA`, `Global`, `EMEA` | Stage 1 (only at depth ≤ 2 and never the leaf) |
| **Modelling scale** | `- Extended Scale`, `- High Confidence`, `- Precise` | Stage 1 |
| **Provider boilerplate, relationships, attributes, brand names** | `demographic global`, `visit most`, `last 30 days`, `McDonald's` | Stage 5, from Skill 1 decisions (brands become their format) |

The ID-type rules are defined once in the setup cell (`ID_WORDS`, `ID_PAREN_RE`, `SCALE_SUFFIX_RE`, `ID_LEVEL_RE`) and used by
the Stage 0 matcher and the Stage 1 SQL alike. If the two ever strip different tokens, ID twins of one segment get different
provisional labels and Stage 2 refuses to merge them; using one definition prevents that.

## Text normalization

Every comparison in the pipeline uses the same function:

```python
def norm(s):   # lowercase, apostrophes removed, "&" -> "and", any other symbol -> space, spaces collapsed
    s = s.lower().replace("’", "").replace("'", "").replace("&", " and ")
    return re.sub(r"\s+", " ", re.sub(r"[^a-z0-9]+", " ", s)).strip()
```

Manual patterns are normalized the same way (`norm_pattern`), so *"Victoria's Secret"* in a manual matches *victorias secret* in
the data and *"Crate & Barrel"* matches *crate and barrel*.

## Where the build writes

Everything goes to the same dataset. Per-topic tables carry the topic slug (`pl_s1_seg_restaurants_dining`); shared tables
accumulate across topics:

| Shared table | Holds |
|---|---|
| `pl_topics_manual`, `pl_manual_source` | every topic's manual, versioned |
| `pl_config_source` | topic configs, adjudication codes, the v5 topic map |
| `pl_term_cache` | Skill 1 decisions that apply to every topic |
| `pl_entity_dict` | Skill 1 typed entities (brands, chains, places) |
| `pl_brand_gazetteer` | brand → subtopic overrides used in Stage 8 |
| `pl_stage_log` | one row per completed stage per topic, with its metrics (the numbers in these pages) |
