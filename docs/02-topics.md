# 02 · Topics and the manual (Stage 0)

**Notebook:** `data_marketplace_claude.ipynb`, cells *Topic config*, *Manual*, *Migration*, 0.1–0.7

## Why

Clustering needs a reference: without one, nothing says whether a cluster is "one subtopic" or "three mixed together".
Stage 0 writes that reference by hand, per topic: a **manual** of subtopics with keyword patterns, and the **provisional label**
those patterns give each segment. The provisional label is not the answer; it is the yardstick Stage 4 uses to measure which
words carry subtopic signal, and Stage 7 uses to measure cluster homogeneity.

## One notebook for every topic

Per topic, two cells change:

- **Topic config:** generic subtopics, the masks used in Stage 5 (`subtopic_mask`, `unknown_entity_mask`, `empty_text`), which
  subtopics list brand names (`chain_subtopics`), how undecided numbers are treated (`numeric_values`: keep, remove or token),
  relationship priority, and a status line.
- **Manual:** the subtopics and their rules.

The *Migration* cell writes every manual and config to BigQuery (`pl_manual_source`, `pl_config_source`), so the later steps never
depend on the notebook: 23 configs, 260 subtopic entries, 290 out-of-scope rules, 113 relationship rules, 44 attributes.

## The manual

| Entry | Holds | Example (Restaurants & Dining v1.2) |
|---|---|---|
| `subtopic` | id, name, definition, priority, include / exclude patterns, examples, optional `scope: path` | `RD08` Quick Service & Fast Food: *mcdonald s, burger king, wendy s, qsr, fast food…* |
| `out_of_scope` | patterns that belong to another topic, with `target_topic`, scope `level` or `path` | grocery delivery → CPG & Grocery |
| `relationship` | how the audience relates to the subject | visitor, frequent visitor, customer, lapsed, intender |
| `attribute` | details kept as columns, not as subtopics | chain, cuisine, recency, spend tier, daypart |
| `in_scope_guard` | paths that are never routed out | Geography: *residents of*, *home location* |

Each topic has general subtopics (`-90`, and `RD99` style "other") for audiences that clearly belong to the topic but to no
specific subtopic. Not every segment has to fit a specific subtopic.

## 0.2 · Snapshot

`pl_s0_snapshot_<topic>` = the topic's December segments **plus** every segment a finished topic routed into it. Before building,
the cell reads every existing `pl_wrapper_*` table and takes the rows whose `final_topic` is this topic, so topics are refined in
sequence and each one receives what the others sent. Demographics: 28,771 segments, 21,154 its own and 7,617 routed in, 120 providers.

## 0.3 · Vocabulary profile

Every level value used by **at least two providers** (one provider's wording is boilerplate, two is vocabulary), with segment and
provider counts and mean depth. This is the evidence for writing the manual: Demographics' top values are *demographic*
(10,917 segments, 49 providers), *demographics*, *age*, *occupation*.

## 0.5 · The matcher

```
levels = provider root dropped, ID-type markers stripped, ID-only levels dropped, norm() applied
1. unless the path matches in_scope_guard: out-of-scope rules with scope "path" on the whole path      → out_of_scope
2. subtopics with scope "path" on the whole path (frames that must beat the leaf)                     → subtopic
3. for each level from the LEAF to the root:
     out-of-scope rules (scope "level")                                                              → out_of_scope
     subtopics in priority order: include matches and exclude does not                               → subtopic
4. nothing matched                                                                                    → unmatched
```

**Deepest level first** is the core rule: in *AlarisRetail > Restaurants > Fast Food & Drive-n Restaurant > … Mcdonald's*, the leaf decides before
the generic headers *Restaurants* and *Fast Food*. The path scope exists for the opposite case, frames that change the meaning of everything below
them: *Installed Tech Product > Security > X* is installed technology, not security interest.

Patterns are compiled once per topic into word-bounded alternations (`\b(?:…)\b`). Each segment gets a status: `specific`,
`generic` (a general subtopic), `out_of_scope` (+ target topic) or `unmatched`, plus its relationships.

## 0.6 · Validating the manual

Before saving, the cell prints what a manual editor needs:

- status shares and coverage per subtopic (segments, providers, share);
- out-of-scope groups with an example each;
- relationship mix;
- providers the manual covers worst (lowest specific share): their vocabulary is missing;
- **frequent leaf values that ended generic or unmatched** and are used by ≥ 2 providers: usually a chain, format or term missing
  from a keyword list. This list drives most manual edits;
- random examples per subtopic, to eyeball precision.

The loop is *run 0.5–0.6 → read → edit the manual → re-run*, and 0.7 saves only when the result is acceptable.

## Results

| Topic | Manual | Segments | Subtopics | Specific | General | Out of scope | Unmatched |
|---|---|---:|---:|---:|---:|---:|---:|
| Automotive | v1 | 44,603 | 15 | 91.3 % | 7.7 % | 0.2 % | 0.7 % |
| B2B & Business | v1 | 79,926 | 15 | 89.4 % | 4.6 % | 4.3 % | 1.7 % |
| CPG & Grocery | v1.2 | 71,959 | 18 | 85.4 % | 11.1 % | 0.9 % | 2.7 % |
| Demographics | v1 | 28,771 | 13 | 90.6 % | 2.3 % | 2.5 % | 4.5 % |
| Education | v1 | 3,868 | 11 | 60.5 % | 13.6 % | 25.5 % | 0.4 % |
| Finance & Insurance | v1 | 19,769 | 15 | 69.9 % | 10.0 % | 11.6 % | 8.5 % |
| Geography & Location | v1.1 | 58,312 | 10 | 76.7 % | 1.4 % | 21.9 % | 0.0 % |
| Healthcare & HCP | v1 | 17,263 | 13 | 75.4 % | 1.6 % | 7.3 % | 15.6 % |
| Interests & Lifestyle | v1 | 42,904 | 13 | 36.1 % | 8.5 % | 53.0 % | 2.3 % |
| Media, TV & Entertainment | v1 | 91,107 | 13 | 63.8 % | 4.3 % | 25.5 % | 6.4 % |
| Politics & Civic | v1 | 22,749 | 10 | 94.6 % | 0.9 % | 1.3 % | 3.2 % |
| Real Estate | v1 | 3,617 | 8 | 42.7 % | 24.6 % | 32.3 % | 0.4 % |
| Restaurants & Dining | v1.2 | 11,077 | 12 | 80.6 % | 16.5 % | 0.5 % | 2.3 % |
| Retail & Shopping | v1 | 41,892 | 19 | 70.9 % | 14.3 % | 6.7 % | 8.1 % |
| Sports | v1 | 19,306 | 19 | 85.3 % | 9.9 % | 1.2 % | 3.6 % |
| Technology & Computing | v2 | 31,300 | 14 | 90.6 % | 4.7 % | 1.3 % | 3.4 % |
| Travel | v1 | 14,198 | 16 | 79.6 % | 17.6 % | 0.4 % | 2.4 % |

Source: `pl_stage_log`, stage `stage0_manual`, latest run per topic. Subtopic counts include working sub-splits (`MD01b`, `BZ11p`)
that merge into one codebook subtopic later.

A high out-of-scope share is a finding, not a failure: half of the v4 *Interests & Lifestyle* basket and a quarter of *Media* and
*Education* are audiences of other topics, and they are flagged and moved instead of being forced into the wrong subtopic.

## Router baskets

The six non-subject baskets (*Other*, *Industry & Firmographics*, *Brands & Brand Affinity*, *Intent / In-Market*,
*Purchase & Transactional*, *Consumer*) get a **router manual** instead of subtopics, generated from the subject topics' manuals
(`build_router_manual`): every subject topic contributes its vocabulary, in a fixed precedence order, so a segment is sent to the
topic of its subject. Path frames are checked first, brand-name collisions found on the Brands basket are dropped
(`ROUTER_DROP_WORDS`), and what matches nothing stays in its basket for the adjudication and gazetteer steps. Their held-out topic
accuracy is in [evaluation](08-evaluation.md).

## Outputs

| Table | One row per |
|---|---|
| `pl_s0_snapshot_<topic>` | segment in the topic (own + routed in), with `routed_from` |
| `pl_topics_manual` | manual entry, versioned (topic + version replaced, other topics untouched) |
| `pl_s0_provisional_<topic>` | segment: provisional subtopic, status, out-of-scope id and target, matched depth and text, relationships |
| `pl_stage_log` | `stage0_manual`: segment count, status counts, subtopic counts |
