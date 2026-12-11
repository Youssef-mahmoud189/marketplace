# 07 · Mapping and the wrapper (Skill 2 → Stage 8)

**Notebook:** `data_marketplace_claude.ipynb`, *Skill 2* pause and cells 8.1–8.6 · **Inputs:** Stages 1, 2, 5, the Skill 2 tables, the
manual · **Output:** `pl_wrapper_<topic>`, one row per segment

## Why

Clusters are groups of texts, not labels. Skill 2 decides what each cluster **is** (a subtopic, a mix, or another topic's
audience) and writes the decisions as data. Stage 8 then applies those decisions deterministically to every segment, so a
finished topic can be rebuilt exactly by running Setup, Config and **Stage 8 only**.

## Skill 2 outputs

Skill 2 reads the Stage 7 packet (one row per cluster: size, providers, top c-TF-IDF terms, 10 central and 5 boundary texts,
provisional-subtopic and entity mix, homogeneity, out-of-scope and negative shares, relationship mix, raw examples; see
[page 06](06-embeddings-clustering.md)) and writes three tables:

| Table | Columns | Meaning |
|---|---|---|
| `pl_cluster_map_<topic>` | `cluster_id, action, subtopic_id, target_topic, confidence, reason` | one decision per cluster |
| `pl_member_rules_<topic>` | `priority, rule_id, scope, any_tokens[], all_tokens[], none_tokens[], subtopic_id, target_topic` | ordered word rules on the normalized text (`canon_text`) |
| `pl_segment_overrides_<topic>` | `priority, override_id, name_regex, apply_when, subtopic_id, target_topic` | regex rules on the **raw** segment name |

### Cluster actions

| Action | When | Effect |
|---|---|---|
| `MAP` | the cluster is one subtopic | every member gets it |
| `MAP_WITH_OVERRIDES` | one main subtopic with identifiable exceptions | the subtopic by default, member rules for the exceptions |
| `PATTERN_LEVEL` | the cluster mixes subtopics | member rules decide; what they miss gets the cluster's best guess at low confidence (`cluster_fallback`) |
| `REROUTE` | the whole cluster belongs to another topic | `target_topic` |

Across the 17 topics and 6 baskets: **854 clusters** (120 `MAP`, 128 `MAP_WITH_OVERRIDES`, 559 `PATTERN_LEVEL`, 47 `REROUTE`),
**333 member rules** (75 global), **1,444 segment overrides** (1,364 `always`, 80 `generic_only`). `PATTERN_LEVEL` dominates
because k is deliberately set high (2–4× the subtopic count): over-splitting is cheap, mixed clusters are expensive, and a word rule
on normalized text is easier to audit than a cluster boundary.

### Member rules

A rule fires on a unit when **any** of `any_tokens` is present (or the list is empty), **all** of `all_tokens` are present, and
**none** of `none_tokens` is. Rules are tried by `priority`, ties broken by `rule_id`. Topic-wide (`scope = 'global'`) rules
apply in every cluster; others only in `MAP_WITH_OVERRIDES` and `PATTERN_LEVEL` clusters (or everywhere when the topic config sets
`rules_in_all_clusters`).

Real rules from Restaurants & Dining:

```
C8  any: [qsr, deli, drive, delis, delicatessens]            → RD08 Quick Service & Fast Food
C4  any: [coffee, bakery, tea, coffees, espresso]            → RD06 Coffee, Cafés & Bakeries
G4  any: [app, doordash, grubhub]                (global)    → RD01 Food Delivery & Takeout
G2  any: [groceries, grocery, supermarkets, condiments] (global) → re-route CPG & Grocery
```

### Segment overrides

Some decisions need the raw name, because normalization removed what decides them (a provider frame like *AccountsGraph*, a
brand Stage 5 masked). Overrides are regexes on `segment_name`:

- `apply_when = 'always'`: the override wins over everything (provider frames, known type errors found in golden review);
- `apply_when = 'generic_only'`: it decides only when the path gave a general subtopic or a fallback (cuisine names, *coffee*,
  *candy shop*). The path wins otherwise.

## 8.1b · Brand gazetteer

`pl_brand_gazetteer` (2,143 brands: CPG 948, Retail 737, Finance 285, Technology 173) holds `brand → topic / subtopic`. Stage 8
regenerates segment overrides from it on every run (ids `GZ*`), in four **forms** that describe how a brand appears in a path:

| Form | Matches | Example |
|---|---|---|
| `poi` | a brand under a visit/purchase header | *PlaceIQ > TV > Retail > Convenience Stores > Citgo > Recent* |
| `predictive` | *Predictive In-Store X Visitors* | |
| `paren` | `> X (Cookie\|Apple\|Android)` | |
| `leaf` | X as a whole level, with *Past Purchasers / Prefers / Purchases* prefixes and *(New) / (SHA256) / Shopper (Web)* suffixes | *> Purchases Tide* |

Destination: a subtopic of this topic, or `self_subtopic` when the brand's target is this topic, or a re-route. Adding a brand is
one table row plus a Stage 8 run. In CPG the gazetteer lifted held-out accuracy from 82 % to 91 %.

## 8.2 · Decision precedence

For every segment (`pl_s1_seg` → pattern → normalized pattern → unit → cluster):

| # | Source | Confidence |
|---|---|---|
| 1 | segment override, `always` | 0.90 |
| 2 | out-of-scope flag from Stage 0 or the entity dictionary → re-route | 0.85 |
| 3 | first matching member rule | 0.80 (global 0.90) |
| 4 | cluster decision (`MAP` / `MAP_WITH_OVERRIDES` / `REROUTE`); `PATTERN_LEVEL` leftovers → fallback | Skill 2's confidence; fallback ≤ 0.55 |
| 5 | segment override, `generic_only`, when 3–4 gave a general subtopic or a fallback | 0.90 |

`needs_review` = confidence < 0.7, or a general subtopic not set by an override. Two more columns are set the same way for every
topic:

- `audience_type`: B2B or B2C from one regex on the raw name (`b2b`, *installed tech*, *firmographics*, *decision makers*,
  *job function / title*, *AccountsGraph*…), a cross-topic B2B view that does not move segments;
- `relationship_primary`: `NON_CUSTOMER` for *N* leaves, else the first relationship in the topic's priority order (default
  `NON_CUSTOMER > LAPSED > LOYAL > CUSTOMER > VISITOR > INTENDER > INTEREST > PROXIMITY`).

### Claude adjudication (baskets and some topics)

For leaves that no vocabulary can decide (a brand name alone, a free-text interest), Claude labels the **leaf** once, and the
decision is stored in `pl_adjudication_<topic>` (`leaf → code`: a subtopic, a topic code, or `SKIP`). Stage 8 re-applies it on
every run to segments not decided by an `always` override or by a `MAP` / `REROUTE` cluster. The leaf key is the last level,
lower-cased, with ID-type, score-tier and number noise removed. Stored adjudications: Consumer 6,259 leaves, Purchase 2,098,
Brands 1,532, Interests 1,398, Intent 559.

### Refresh round: carry-over and no bounce-back

Topics are refined in sequence, and each topic's snapshot includes what other topics routed into it. When a topic is rebuilt
(`REFRESH_MODE`):

- **Carry-over:** an own segment keeps its previous topic and subtopic unless a **rule or override** decides it now. Cluster
  decisions and vocabulary flags are defaults; a new cluster can mix segments from several old clusters, and a default should not
  undo a decision that held.
- **No bounce-back:** a segment another topic deliberately sent here stays here unless this topic has an **explicit override**
  sending it back. Defaults never bounce. Every segment ends up kept by exactly one topic (with the general subtopic and
  `needs_review` when nothing here decides it).

The lesson logged in Politics: when the receiving topic is right and the sender wrong, the fix has to be an explicit override in
the sender, otherwise no-bounce keeps the error.

## 8.3 · Checks

Rows in = rows out = distinct segments (assert); no segment without a cluster; review queue; re-routes; agreement with the Stage 0
provisional label on specific subtopics (a sanity check, not accuracy: disagreement is often the clustering correcting the manual);
subtopic shares and providers; subtopic × relationship; how each segment was decided.

## Results

| Topic | Segments | Re-routed out | Needs review | Negative | Agreement with Stage 0 |
|---|---:|---:|---:|---:|---:|
| Automotive | 44,603 | 239 | 3,852 | 13 | 0.88 |
| B2B & Business | 79,926 | 5,103 | 4,988 | 7 | 0.71 |
| CPG & Grocery | 71,959 | 2,011 | 3,895 | 0 | 0.86 |
| Demographics | 28,771 | 8,290 | 1,119 | 21 | 0.64 |
| Education | 3,868 | 1,467 | 169 | 0 | 0.53 |
| Finance & Insurance | 19,769 | 4,497 | 1,397 | 40 | 0.78 |
| Geography & Location | 58,312 | 13,959 | 225 | 3,834 | 0.78 |
| Healthcare & HCP | 17,263 | 1,472 | 3,089 | 3 | 0.76 |
| Interests & Lifestyle | 42,904 | 26,035 | 2,242 | 7 | 0.72 |
| Media, TV & Entertainment | 91,107 | 28,735 | 4,852 | 1 | 0.82 |
| Politics & Civic | 22,749 | 442 | 576 | 2 | 0.95 |
| Real Estate | 3,617 | 1,587 | 229 | 1 | 0.74 |
| Restaurants & Dining | 11,077 | 159 | 1,329 | 103 | 0.89 |
| Retail & Shopping | 41,892 | 5,902 | 5,761 | 1 | 0.82 |
| Sports | 19,306 | 87 | 1,961 | 44 | 0.91 |
| Technology & Computing | 31,300 | 1,876 | 1,477 | 1 | 0.85 |
| Travel | 14,198 | 169 | 1,571 | 15 | 0.92 |

Baskets (everything is re-routed by design): Other 155,750 · Industry & Firmographics 32,238 · Brands 15,816 (80 review) ·
Consumer 16,602 (8,180 review) · Purchase 13,544 (130) · Intent 10,576 (31).

Source: `pl_stage_log`, stage `stage8_wrapper`, latest run per topic. Segment counts include segments routed in from other topics,
so the topic totals add up to more than the catalog.

## The wrapper

| Column group | Columns |
|---|---|
| decision | `report_month`, `source_topic`, `final_topic`, `subtopic_id`, `subtopic_name`, `reroute_topic`, `decision_source`, `confidence`, `needs_review`, `cluster_action` |
| audience | `relationship_primary`, `relationships[]`, `is_negative`, `audience_type` |
| attributes | `attr_chain`, `attr_cuisine`, `attr_recency`, `attr_freq_tier`, `attr_spend_tier`, `attr_daypart`, `attr_score_tier` |
| trace | `cluster_id`, `embed_text`, `canon_text`, `pattern_id`, `norm_pattern_id`, `s0_provisional`, `run_id`, `created_at` |
| concepts (added by C6) | `concept_id`, `concept_name`, `concept_source`, `concept_confidence`, `facets[]`, `signal` ([page 09](09-concepts.md)) |

The wrappers are the input of the concept pipeline and, through the reference build ([page 11](11-references.md)), of the
monthly routing.
