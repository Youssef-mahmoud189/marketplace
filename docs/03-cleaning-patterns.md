# 03 · Cleaning and pattern compression (Stages 1–2)

**Notebook:** `data_marketplace_claude.ipynb`, cells 1.1–1.4 and 2.1–2.4

## Stage 1 · Base cleaning and depth split

### Why

Remove only what is certainly noise, and record everything removed. Every judgement call (is *visitor* a relationship? is
*demographic global* boilerplate? is *Olive Garden* a format?) is left to Skill 1, which sees the evidence of Stages 3–4.

### What is removed

One SQL statement (`S1_SQL`) per topic. At **token** level, inside a level:

| Rule | Example |
|---|---|
| channel and ID markers in parentheses (`ID_PAREN_RE`) | *High Income Professionals (HEM)* → *High Income Professionals* |
| modelling-scale suffixes (`SCALE_SUFFIX_RE`) | *Movers - Extended Scale* → *Movers* |
| leading asterisks, stray punctuation, double spaces | **AlarisPeople* → *AlarisPeople* |

At **level** level, a whole level is dropped with a reason:

| Reason | Condition | Example |
|---|---|---|
| `channel_id_level` | the level is only an ID type or channel (`ID_LEVEL_RE`) | *MAID*, *Cookies*, *HEM SHA256*, *Xandr*, *Optimized for TV* |
| `channel_id_only` | nothing is left after token cleaning | *(Web)* |
| `geo_level` | a country or region wrapper at depth ≤ 2 that is not the leaf | *US*, *CA*, *Global*, *EMEA* |
| `code_level` | a vendor code | *USP0682* |
| `flag_leaf` | the leaf is a flag (`1 0 y n yes no true false`) | *> Yes*, *> 0* |
| `empty_level` | empty | |

A flag leaf is not lost: its value is kept in `leaf_flag`, and *N / No / false / 0* set **`is_negative`** (a non-customer
audience: *Skydeo > B2B > Married > No*).

**Not touched:** brand names, product lines, relationship words, entities.

### Depth columns

The kept levels are split into fixed columns, so later stages can compare providers by position:

| Column | Holds |
|---|---|
| `d0` | first kept level (usually the provider or its data brand) |
| `d1`, `d2`, `d3` | the next three levels |
| `d4_plus` | middle levels beyond `d3` |
| `leaf` | the last kept level |

Plus `name_clean`, `name_norm`, `levels_clean[]`, `levels_norm[]`, `path_len`, the Stage 0 fields, and `removed_log[]`: one entry
per change with depth, original, kept value and reason.

### Checks

Rows in = rows out (assert); no empty paths (names in non-Latin scripts get a placeholder and are routed by Stage 8 overrides);
what was removed by reason, with examples; flag leaves and their polarity; structure per provider; before/after sample.

Demographics: 28,771 segments, mean 4.76 kept levels (max 10); removed 3,419 ID-type levels, 2,030 geography wrappers, 298 flag
leaves (21 negative), and tokens in 1,278 levels; 28,771 raw names → 26,213 distinct clean names.

## Stage 2 · Pattern compression

### Why

The same audience is published once per ID type and channel. Counting each copy would weight statistics and clusters by how
many channels a provider sells, not by meaning. Stage 2 collapses the copies into one **pattern**; all later work is on patterns,
and labels flow back to every segment through the map.

### The key

```
pattern_id = MD5( provider | name_norm | lower(leaf_flag) )
```

- `name_norm` is the cleaned, normalized name, so the copies that differ only by ID type collapse;
- the provider is in the key, so two providers' identical names stay separate here (they merge later, in Stage 5, after
  normalization);
- the **leaf flag is in the key**, so *X > Y* and *X > N* never merge;
- MD5 of the key makes the id stable across runs and months, which the monthly pipeline relies on.

Each pattern keeps its segment ids, up to three example names, the provisional subtopic (top value), the number of distinct
provisional values, out-of-scope flag and relationships.

### Checks

- segments = mapped segments = distinct mapped = segments in patterns (the map is exactly 1:1);
- **provisional conflicts = 0**: a pattern whose copies got different Stage 0 labels means Stage 1 removed a meaningful level (or
  Stage 0 and Stage 1 stripped different ID tokens). The cell stops on it;
- compression per provider and the largest merged patterns.

### Results

| Topic | Segments | Patterns | Compression | Largest pattern |
|---|---:|---:|---:|---:|
| Automotive | 44,603 | 40,158 | 10.0 % | 11 |
| B2B & Business | 79,926 | 72,592 | 9.2 % | 8 |
| CPG & Grocery | 71,959 | 55,084 | 23.5 % | 9 |
| Demographics | 28,771 | 26,246 | 8.8 % | 9 |
| Education | 3,868 | 3,476 | 10.1 % | 6 |
| Finance & Insurance | 19,769 | 17,328 | 12.3 % | 6 |
| Geography & Location | 58,312 | 56,582 | 3.0 % | 6 |
| Healthcare & HCP | 17,263 | 16,600 | 3.8 % | 6 |
| Interests & Lifestyle | 42,904 | 36,907 | 14.0 % | 9 |
| Media, TV & Entertainment | 91,107 | 81,762 | 10.3 % | 9 |
| Politics & Civic | 22,749 | 21,656 | 4.8 % | 6 |
| Real Estate | 3,617 | 3,392 | 6.2 % | 6 |
| Restaurants & Dining | 11,077 | 10,053 | 9.2 % | 9 |
| Retail & Shopping | 41,892 | 35,565 | 15.1 % | 9 |
| Sports | 19,306 | 16,214 | 16.0 % | 9 |
| Technology & Computing | 31,300 | 28,030 | 10.4 % | 6 |
| Travel | 14,198 | 10,952 | 22.9 % | 9 |

Provisional conflicts were 0 in every topic. Compression varies with how many providers sell per-channel copies: in Demographics
*Start.io* compresses 73 % (1,273 segments → 341 patterns, up to 9 copies of *Demographics > Gender > Female*) while most providers
compress 0 %. The large compression comes later: Stage 5 turns the 26,246 Demographics patterns into 10,684 normalized patterns.

## Outputs

| Table | One row per |
|---|---|
| `pl_s1_seg_<topic>` | segment: cleaned levels, depth columns, leaf flag, negative flag, removal log, Stage 0 fields |
| `pl_s2_patterns_<topic>` | pattern: depth columns, segment ids, examples, provisional subtopic, flags |
| `pl_s2_segment_pattern_<topic>` | segment → pattern |
