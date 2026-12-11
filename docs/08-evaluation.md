# 08 · Evaluation

**Notebooks:** `data_marketplace_claude.ipynb` cells 8.4–8.5 · `data_marketplace_concepts.ipynb` C5.3–C5.4 ·
`phase2_part1_build_references.ipynb` section 8 · **Log:** `pl_stage_log`, stage `evaluation` and `concept_c5`

## Principles

1. **Labels are blind.** Golden samples are labelled by Claude from the raw segment name without seeing the prediction; the user
   spot-checks. The comparison is made afterwards, in SQL.
2. **Tuning and measuring use different samples.** Fixes are found on sample 1 (in-sample). The reported accuracy is a sample
   that no fix was tuned on (held-out). When a held-out sample was later used to fix something, a new sample was drawn for the
   next measurement, and the log says which number was measured before which fix.
3. **Fixes are type-level.** A golden error is fixed by a rule, an override or a gazetteer entry that covers every segment of its
   type, never by editing the one sampled segment.
4. **Accuracy is measured against the current wrapper**, not against the prediction stored at sampling time, so a later fix that
   breaks an earlier label shows up.

## Golden samples (subtopics)

`pl_golden_<topic>` (sample 1) and `pl_golden2_<topic>` (sample 2, drawn from segments **not** in sample 1):

```sql
-- per final group (subtopic, or '->' + re-route topic): 12 segments by a seeded hash, plus 15 segments from the review queue
ROW_NUMBER() OVER (PARTITION BY grp ORDER BY FARM_FINGERPRINT(CONCAT(segment_id, 'golden2'))) <= 12
OR segment_id IN (15 needs_review segments ordered by FARM_FINGERPRINT(CONCAT(segment_id, 'golden2r')))
```

Stratifying by group makes small subtopics as visible as large ones; the review-queue rows check the low-confidence tail. Tables
are created once (`CREATE TABLE IF NOT EXISTS`), so labels are never overwritten.

A label is `label_subtopic_id` (+ `label_topic`); a segment that belongs elsewhere gets only `label_topic`. Correct = same subtopic,
or same re-route topic. Topic accuracy compares `final_topic` only. **Segment-weighted** accuracy weights each sampled segment by
its group's size, so it estimates accuracy over the catalog rather than over the stratified sample.

## Results (subtopics)

| Topic | Held-out sample | Subtopic | Topic | Segment-weighted |
|---|---|---:|---:|---:|
| Automotive | sample 3, 207 | 88.4 % | 100 % | 84.6 % |
| B2B & Business | refresh check | 89 % *semantic* | 99 % | |
| CPG & Grocery | sample 2 | 91 % | | |
| Demographics | sample 3, 254 | 87.4 % | 91.7 % | 98.1 % |
| Education | sample 2 | 95 % | | |
| Finance & Insurance | sample 2 | 97 % | | |
| Geography & Location | sample 2 | 89 % | | |
| Healthcare & HCP | sample 2 | 87 % | | |
| Interests & Lifestyle | sample 1 only | 92 % *in-sample* | | |
| Media, TV & Entertainment | sample 2, 315 | 80.6 % | 86 % | 86.9 % |
| Politics & Civic | sample 2 | 82 % | | |
| Real Estate | sample 2 | 98 % | | |
| Restaurants & Dining | sample 2 | 94 % | | |
| Retail & Shopping | sample 2 | 88 % | | |
| Sports | sample 2, 254 | 92.9 % | 100 % | 97.0 % |
| Technology & Computing | sample 2 | 94 % | | |
| Travel | sample 2 | 90 % | | |

Baskets are evaluated at **topic** level (their job is routing):

| Basket | Held-out sample | Topic accuracy | Segment-weighted | First pass (sample 1) |
|---|---|---:|---:|---:|
| Brands & Brand Affinity | 202 | 88.6 % | 92.9 % | 64.7 % |
| Intent / In-Market | 215 | 74.4 % | | 66.1 % |
| Purchase & Transactional | 203 | 79.3 % | 87.8 % | 54.4 % |

Source: `pl_stage_log`, stage `evaluation`, latest row per topic. Blank cells were not logged for that topic. *Semantic* (B2B) is a
refresh-round check of a sample of the rebuilt wrapper read for meaning, logged as `semantic_subtopic_precision`; the refresh-round
rows log it for every topic (77–97 %).

What the numbers say:

- Topics whose audiences are **types** (Real Estate, Finance, Education, Technology) reach 94–98 %; topics with a long tail
  of **named things** (Media titles, Politics issues and candidates, Healthcare conditions) sit at 80–88 %.
- Baskets start low (54–66 %) and are lifted by adjudication and the gazetteer; Intent stays lowest because its residual errors
  are genuinely ambiguous (home services, finance vs auto, gifts).
- The difference between in-sample and held-out is the honest cost of tuning: Media 92.7 % in-sample vs 80.6 % held-out.

## Concepts

Same design, per subtopic: up to **3 segments per concept + 4 random segments per subtopic**, sample 1 to tune, sample 2 held
out, plus for the finished topics a **blind golden** or **fresh hold-out** sample drawn after all fixes (`concept_c5` and the
concept config):

| Topic | Concepts | Blind / fresh hold-out | Sample 2 (logged after fixes) |
|---|---:|---|---:|
| Travel | 85 | blind 92.8 % | 99.7 % |
| Restaurants & Dining | 65 | blind 92.6 % | 98.7 % |
| Sports | 97 | blind 91.9 % | 97.4 % |
| Geography & Location | 100 | blind 98.0 %, fresh 98.1 % | 100 % |
| Media, TV & Entertainment | 122 | blind 90.3 %, fresh 89.4 % | 90.0 % |
| Technology & Computing | 127 | blind 90.3 %, fresh 83.2 % / 81.2 % | 90.3 % |
| Finance & Insurance | 78 | blind 88.9 % | 93.4 % |
| Retail & Shopping | 117 | blind 88.5 % | 85.4 % |
| CPG & Grocery | 135 | blind 87.1 %, fresh 90.0 % | 89.7 % |
| Automotive | 75 | blind 87.0 % | 91.3 % |
| B2B & Business | 166 | fresh 85.0 % | 90.8 % |
| Demographics | 141 | | 96.8 % |
| Education | 65 | | 98.5 % |
| Healthcare & HCP | 170 | | 96.6 % |
| Interests & Lifestyle | 145 | | 96.8 % |
| Politics & Civic | 65 | | 92.5 % |
| Real Estate | 55 | | 99.4 % |

Read the blind / fresh column as the accuracy: the sample-2 column was re-scored after fixes, so it is partly in-sample.

## The reference build's honest test

The monthly routing ([page 11](11-references.md)) is tested with **leave-one-provider-out**: for each provider, its segments are
routed using rules and memory built **without** that provider, and only decisions the rules make alone count. Result:
**93.1 % topic accuracy at 32.4 % coverage, 93.7 % subtopic accuracy at 17.3 % coverage.** Coverage is low by design: the
routing decides only what it is sure of and sends the rest to the skill queue.

## Production QC

After the build, every batch the categorizer skill decides is checked by a separate judge session: a blind sample of 40 segments
per batch (seeded hash), labels recorded before the decisions are seen, verdicts per level (exact / acceptable / wrong), pass rule
from the config, and group-level corrections before publishing. This is the Phase 2 process and is documented with the skill.
