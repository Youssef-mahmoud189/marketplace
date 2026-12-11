# 09 · Concepts (Stages C0–C6)

**Notebook:** `data_marketplace_concepts.ipynb` · **Input:** `pl_wrapper_<topic>` (subtopic pipeline, Stage 8) ·
**Output:** `pl_concepts_<topic>` and concept columns on the wrapper

## Why

A subtopic is too coarse for navigation: *Hotels & Lodging* holds luxury guests, budget travellers, extended stays and 30 hotel
brands. The **concept** is the level a buyer browses ("Luxury hotel guests", not the 30 brands). Two things are deliberately **not**
concepts:

- **facets**, cross-cutting tags that apply in any subtopic: *Luxury, Budget, Business, Family, Frequent* (plus topic ones:
  cuisine and *Breakfast / Late night* in Restaurants, *women / men / kids* in Retail, brand origin in Automotive, State in Geography);
- **signal**, the kind of evidence: *Visited, Purchased, Intent, Interest, Loyal, Lapsed, Non-customer*, mapped from
  `relationship_primary`.

So *Frequent luxury hotel visitors* = concept *Luxury hotel guests* + facets *Luxury, Frequent* + signal *Visited*.

**The unit is the subtopic.** Each subtopic has its own codebook, route, k and floors, and its clusters can only be mapped to its
own concepts. A run covers every subtopic of one topic; per topic, two cells change: `CONCEPT CONFIG` and `CODEBOOK & DICTIONARIES`.

## The codebook

`pl_concept_codebook`: `topic, subtopic_id, concept_id, concept_name, definition, examples, facets, source, status, version`.
Every subtopic has a General concept `<SUB>-C90`. Example, *TR01 Hotels & Lodging*:

| Concept | Definition |
|---|---|
| TR01-C01 Luxury hotel guests | luxury hotels and five-star brands (Ritz-Carlton, Four Seasons, St. Regis, Waldorf Astoria…) |
| TR01-C03 Midscale, economy & budget stays | upper-midscale to economy brands, motels, hostels, value and deal-seeking audiences |
| TR01-C04 Extended-stay guests | Residence Inn, Homewood Suites, Staybridge, Extended Stay America… |
| TR01-C05 Resort & getaway guests | resorts, all-inclusives, casino, ski and beach destinations |
| TR01-C06 B&B, boutique & independent stays | |
| TR01-C90 Hotels & lodging (general) | no scale, type or brand signal |

C0.4 validates the codebook before anything is written and stops on: a subtopic without a codebook, duplicate ids, a missing
`-C90`, an id not prefixed with its subtopic, an unknown route, a rule pointing to an unknown concept, a regex that does not compile,
or a **look-around** (rules must be RE2-safe so BigQuery can run them too).

## Routes

| Route | For | What happens |
|---|---|---|
| `entity` | subtopics of brands and places (hotels, airlines, chains, car makes) | dictionary rules first (C2), leftovers clustered (C3) |
| `theme` | subtopics of ideas (leisure styles, outdoor, behaviour & spend) | everything clustered (C3) |
| `none` | subtopics too uniform to split (Business Travel) | every segment gets the General concept, plus facets |

## C1 · "What" text and signal

The concept level reads the **raw path**: the subtopic pipeline's `canon_text` masks brand names, and here the brand is the
evidence.

- `concept_text` = the last three meaning levels: provider level, ID-type levels, geography wrappers and signal-only levels
  (*recent, frequent visitors, likely, 30 days, tier 2, Y/N…*) removed;
- `embed_norm` = the last two meaning levels, normalized, with signal words (*visitors, buyers, enthusiasts, intenders, fans…*)
  removed: the clustering unit;
- `signal` from `relationship_primary`.

Technology: 30,646 segments, no empty texts, signal mix Unspecified 11,766 · Interest 7,230 · Intent 5,618 · Purchased 5,599.

## C2 · Entity route (dictionary)

`pl_concept_rules`, ordered per subtopic, **first match wins**:

| Rule type | Active rules | Role |
|---|---:|---|
| `type_keyword` | 2,863 | a word that defines the concept (*extended stay*, *motel*, *steakhouse*) |
| `brand_dict` | 614 | a brand → its concept (*Ritz-Carlton* → luxury) |
| `vendor_scale` | 4 | the vendor states the scale (*Luxury Hotels* header) |
| `parent_dict` | 2 | a parent company when no brand matches |
| `fallback_override` | 59 | decides only when nothing else did |
| `negation_guard` | 14 | blocks a keyword in a negated or misleading context |
| `hint` | 247 | not a concept: the segment probably belongs to another subtopic |

Totals: 3,556 concept rules + 247 hints, 3,803 active, 415 of them added by Skill 3. Order within a subtopic: defining type
keyword → specific brand → vendor-stated scale → parent company → generic type keyword, so *"Hilton Garden Inn"* is decided by the
brand before the generic word *inn*.

Demographics adds a **band parser**: ages, income, net worth, home value, length of residence and child age are parsed from
numbers (midpoint / two-band rule) and written as overrides, because a regex
cannot compare numbers.

## C3 · Theme route (clustering within each subtopic)

Everything C2 did not decide is grouped into units (`subtopic_id`, `embed_norm`), embedded with the same model as subtopic Stage 6
(all-MiniLM-L6-v2, normalized; TF-IDF + SVD fallback), and clustered **inside its own subtopic**:

| Parameter | Value |
|---|---|
| k scanned | `k_factor (1, 3)` × the subtopic's concept count, capped by the number of units |
| Choice | best cosine silhouette (sample ≤ 4,000), KMeans `n_init = 10`, weights ln(1 + segments) |
| Stability | ARI between 3 runs |
| Too small | < 6 units → one cluster; Skill 3 reads every member |
| Suggestion | nearest concept definition **of the same subtopic** (embedded too); a hint for Skill 3, never applied as-is |

Concept clusters are smaller and less separable than subtopic clusters (Technology: k 8–48 per subtopic, silhouette 0.08–0.32,
stability 0.39–0.82), which is why the rules carry most of the weight and clustering handles the leftovers. The comparison with the
subtopic clustering is on [page 06](06-embeddings-clustering.md#the-same-method-one-level-down-concept-clustering-stage-c3).

| Topic | Units clustered | Clusters | | Topic | Units clustered | Clusters |
|---|---:|---:|---|---|---:|---:|
| Automotive | 5,141 | 129 | | Interests & Lifestyle | 1,083 | 178 |
| B2B & Business | 10,843 | 398 | | Media, TV & Entertainment | 4,521 | 227 |
| CPG & Grocery | 13,171 | 247 | | Politics & Civic | 520 | 99 |
| Demographics | 5,108 | 268 | | Real Estate | 72 | 31 |
| Education | 182 | 49 | | Restaurants & Dining | 2,294 | 113 |
| Finance & Insurance | 3,599 | 139 | | Retail & Shopping | 10,003 | 192 |
| Geography & Location | 311 | 108 | | Sports | 4,458 | 112 |
| Healthcare & HCP | 744 | 192 | | Technology & Computing | 2,506 | 264 |
| | | | | Travel | 5,396 | 156 |

**Refresh round (C3.6):** a new cluster inherits a concept when ≥ 80 % of its segments' text had that concept last run
(confidence 0.85); only the rest goes to Skill 3.

## Skill 3

Per subtopic, Claude reads the cluster packet and the unknown-entity packet and writes:

| Table | Content |
|---|---|
| `pl_concept_cluster_map_<topic>` | per cluster: `map` (→ concept) · `hint` (→ another subtopic) · `split` (member rules decide) |
| `pl_concept_member_rules_<topic>` | pattern rules inside mixed clusters (`cluster_id` NULL = the whole subtopic) |
| `pl_concept_overrides_<topic>` | single segments or name patterns |
| `pl_concept_rules`, `source = 'skill3'` | dictionary additions (brands, places, keywords) |
| `pl_concept_codebook`, `source = 'skill3'` | **new concepts**, only when they clear the floors; otherwise the cluster maps to an existing concept or General |

## C4 · Assemble

One concept per segment, by precedence:

1. override by segment id · 2. override by name pattern (0.95)
3. entity rule (manual, then Skill 3, by priority)
4. member rule, cluster-specific then subtopic-wide (0.85)
5. cluster map
6. General `<SUB>-C90`

Facets = the concept's codebook facets + the topic's `facet_rules` on the raw name + *Frequent* when `attr_freq_tier` is present.

## C5 · Validate

- **Floors:** a concept needs ≥ 3 providers and ≥ 15 segments (`min_providers`, `min_segments`); below is a merge candidate.
  Geography has the most concepts below the floor (52).
- **General share** per subtopic: how much the codebook leaves undecided.
- **Subtopic hints:** segments the rules say belong to another subtopic, listed for review.
- **Golden samples** per subtopic (method and results: [evaluation](08-evaluation.md#concepts)).

## C6 · Publish and feedback

C6.1 writes the concept columns to the wrapper and **registers the topic as concept-built**: from then on every move (by the user,
by Claude, or by another topic) assigns topic → subtopic → concept automatically through `pl_move_queue` + `pl_apply_moves()`, and
the topic appears in the dashboard view `pl_concepts_all`. C6.2 queues subtopic hints as `pending`; Claude reviews every row
(approve, reject or pin a concept), and only approved rows move. A rejection is a decision and is never queued again.

## Results

| Topic | Subtopics | Concepts | General share | Below floor | Segments |
|---|---:|---:|---:|---:|---:|
| Automotive | 14 | 75 | 13.1 % | 2 | 44,572 |
| B2B & Business | 13 | 166 | 16.9 % | 7 | 74,819 |
| CPG & Grocery | 18 | 135 | 20.1 % | 3 | 70,422 |
| Demographics | 13 | 141 | 3.0 % | 21 | 19,443 |
| Education | 9 | 65 | 16.6 % | 18 | 2,506 |
| Finance & Insurance | 15 | 78 | 27.8 % | 8 | 15,173 |
| Geography & Location | 9 | 100 | 1.0 % | 52 | 44,139 |
| Healthcare & HCP | 13 | 170 | 13.9 % | 35 | 15,749 |
| Interests & Lifestyle | 13 | 145 | 14.0 % | 8 | 15,899 |
| Media, TV & Entertainment | 11 | 122 | 8.4 % | 11 | 61,793 |
| Politics & Civic | 10 | 65 | 3.2 % | 16 | 22,297 |
| Real Estate | 8 | 55 | 6.0 % | 14 | 2,349 |
| Restaurants & Dining | 12 | 65 | 17.5 % | 3 | 11,159 |
| Retail & Shopping | 19 | 117 | 34.7 % | 2 | 36,054 |
| Sports | 19 | 97 | 17.3 % | 3 | 18,804 |
| Technology & Computing | 14 | 127 | 10.6 % | 3 | 30,646 |
| Travel | 15 | 85 | 21.3 % | 5 | 14,100 |
| **Total** | **225** | **1,808** | | | |

Sources: `pl_concept_codebook` (distinct concept ids per topic), `pl_stage_log` stages `concept_c4` / `concept_c5` (latest run per
topic). The production codebook (`p2_codebook_names`) holds the same 1,808 concepts.
