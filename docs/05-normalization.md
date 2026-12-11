# 05 · Normalization (Stage 5)

**Notebook:** `data_marketplace_claude.ipynb`, cells 5.1–5.7 · **Inputs from Skill 1:** `pl_norm_decisions_<topic>`,
`pl_term_cache`, `pl_entity_dict`

## Why

Embeddings place texts by every word in them. Left raw, *GroundTruth > Restaurants > Quick Service Restaurant Visitors > McDonald's Visitors* and
*AudienceMix > Lifestyle > Dining > Frequent and Recent McDonalds Visitor* would sit apart because of provider words, a brand name and relationship words,
although they are the same audience type. Stage 5 rewrites every pattern into the words that say **what the audience is**, and
moves the rest into structured fields, so that Stage 6 clusters meaning and nothing else.

## Skill 1 decisions

Skill 1 read the Stage 4 packets and decided, per term (globally, per topic, or per provider and depth):

| Action | Effect in Stage 5 | Example |
|---|---|---|
| `REMOVE` | dropped (boilerplate) | *demographic global*, *segmentation*, *audiences* |
| `TO_RELATIONSHIP` | moved to the relationships field | *visitor*, *frequent visitor*, *in market*, *lapsed* |
| `TO_ATTRIBUTE` | moved to an attribute column (recency, frequency, spend, daypart, score tier, cuisine) | *last 30 days*, *heavy*, *high spender*, *breakfast* |
| `TOPIC_GENERIC` | dropped, unless inside a protected manual phrase | *restaurant*, *dining* (but *fine dining*, *fast food* survive) |
| `KEEP` | kept | *pizza*, *steakhouse* |
| `ENTITY_TOKEN` | part of a name | |

and typed entities: *Olive Garden* → *casual family dining chain*, a brand that belongs to another topic → out of scope with its
target. Decisions are looked up most specific first: provider and depth, then topic, then the global cache.

| Topic | Term decisions | Reused from earlier topics | Typed entities |
|---|---:|---:|---:|
| Automotive | 623 | 121 | 84 (+12 out of scope) |
| Restaurants & Dining | 285 | — | 80 typed chains |
| Travel | 362 | — | 167 (+22 out of scope) |
| Technology & Computing | 635 | 417 | |
| Media, TV & Entertainment | 591 | 438 | |
| Demographics | 380 | — | (34 out of scope) |

Source: `pl_stage_log`, stage `skill1_normalization`. The global term cache reached 157–166 terms by the later topics; later topics re-used hundreds of
decisions instead of re-deciding them.

## 5.2 · The normalizer

For every level of every pattern, in this order:

1. **Typed entities from Skill 1.** The longest matching entity phrase is replaced by its mask (*casual family dining chain*); the
   name is kept as an attribute (`attr_chain`), and an out-of-scope entity flags the pattern with its target topic.
2. **Chains known by the manual.** Manual patterns of `chain_subtopics` that contain a real name word (not a format, keep or
   generic word) are replaced by the mask of their subtopic (`subtopic_mask`: `RD08` → *quick service fast food chain*). Format
   phrases (*fast casual*) stay as text.
3. **Protected phrases.** Manual phrases that contain a generic word next to a meaningful one keep the generic word.
4. **Token decisions.** Each remaining token gets its action.
5. **Unknown entities.** At an entity-like depth (Stage 3), undecided words are treated as a **name** and replaced by
   `unknown_entity_mask` (*local restaurant*); meaningful words around them survive (*los cucos mexican cafe* → *local restaurant
   mexican cafe*). An undecided word counts as a name only if it is rare: used by ≤ `unknown_word_max_providers` providers.
6. **Numbers.** Undecided pure numbers follow `numeric_values`: keep, remove, or `token` (a placeholder *num*, so a dimension such
   as *female 30 34* → *female num* survives).
7. Empty levels disappear; depths re-align.

Then:

```
embed_text = depth-free, de-duplicated words of what remains, in order
canon_text = the sorted SET of those words                      (word order can no longer split two patterns)
norm_pattern_id = MD5(canon_text | neg / pos)                   (non-customer audiences keep their own id)
```

## 5.5 · Compression across providers

Patterns with the same `canon_text` and polarity become one **normalized pattern**, the clustering unit of Stage 6, regardless of
provider. Each keeps: segment and pattern counts, providers (top 5), examples, the most common entity hint and provisional subtopic
with their shares, relationship mix, out-of-scope share and target.

| Topic | Segments | Patterns | Normalized patterns | Compression vs patterns | Patterns with a typed entity |
|---|---:|---:|---:|---:|---:|
| Automotive | 44,603 | 40,158 | 5,456 | 86 % | 33,116 |
| B2B & Business | 79,926 | 72,592 | 52,302 | 28 % | 0 |
| CPG & Grocery | 71,959 | 55,084 | 29,650 | 46 % | 1,931 |
| Demographics | 28,771 | 26,246 | 10,684 | 59 % | 0 |
| Education | 3,868 | 3,476 | 1,637 | 53 % | 0 |
| Finance & Insurance | 19,769 | 17,328 | 5,145 | 70 % | 5,610 |
| Geography & Location | 58,312 | 56,582 | 15,822 | 72 % | 35,954 |
| Healthcare & HCP | 17,263 | 16,600 | 9,122 | 45 % | 0 |
| Interests & Lifestyle | 42,904 | 36,907 | 15,677 | 58 % | 1,314 |
| Media, TV & Entertainment | 91,107 | 81,762 | 54,581 | 33 % | 6,734 |
| Politics & Civic | 22,749 | 21,656 | 2,658 | 88 % | 0 |
| Real Estate | 3,617 | 3,392 | 1,006 | 70 % | 107 |
| Restaurants & Dining | 11,077 | 10,053 | 1,637 | 84 % | 5,919 |
| Retail & Shopping | 41,892 | 35,565 | 14,350 | 60 % | 15,837 |
| Sports | 19,306 | 16,214 | 5,410 | 67 % | 4,379 |
| Technology & Computing | 31,300 | 28,030 | 13,171 | 53 % | 7,414 |
| Travel | 14,198 | 10,952 | 3,196 | 71 % | 5,342 |

Source: `pl_stage_log`, stage `stage5_normalization`. Topics whose audiences are types (Politics, Automotive, Restaurants) compress
most; topics of free-form names (B2B job titles, Media titles) least, which is why they get the largest k in Stage 6.

## 5.6 · Validation and Loop A

The cell reports typed and untyped entity counts by source, patterns empty after normalization, patterns with a relationship,
out-of-scope patterns, the largest normalized patterns (what the clustering will see) and a before/after sample.

**Residual words** are words left in `embed_text` that no decision covers and that are not mask words. A residual word used by
**≥ 3 providers** is a **Loop A candidate**: possible boilerplate that Stage 4 did not flag. Candidates go back to Skill 1 as a small
delta packet, and Stages 5–7 re-run. Demographics: 2,062 residual words, 1,245 used by ≥ 3 providers, led by *interest*,
*professional*, *owner*.

Stage 6.5 repeats the check after clustering, from the other side: words that drive the clusters without subtopic signal
([embeddings & clustering](06-embeddings-clustering.md#65--bias-re-check-loop-a)).

### What the first Loop A changed (v2)

After the first topic's Loop A: brand fragments next to a typed chain are dropped; unknown names become *local restaurant* while
cuisine and format words stay; stopwords and *restaurant(s)* never reach the text; and patterns merge on their **set of words**
(`canon_text`), so word order no longer splits them.

## Outputs

| Table | One row per |
|---|---|
| `pl_s5_pattern_norm_<topic>` | Stage 2 pattern: normalized levels and text, `embed_text`, `canon_text`, relationships, attribute columns, entities and their sources, entity hint, out-of-scope flag, `norm_pattern_id` |
| `pl_s5_norm_patterns_<topic>` | normalized pattern (the clustering unit) with its aggregates |
| `pl_s5_residual_terms_<topic>` | residual word: counts, providers, example, Loop A flag |
