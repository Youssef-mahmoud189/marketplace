# 10 · Where Claude decides (Skills 1–3, adjudication, golden labels)

The notebooks are deterministic. Every judgement is made by Claude at a **pause** in a chat session connected to BigQuery, and is
written as **rows in a table** the next stage reads. Nothing Claude decides lives only in a conversation: re-running the
notebook from the tables reproduces the result, and every decision row records who decided it (`decided_by`) and, in most tables,
when, why (`reason` / `note`) and with what `confidence`.

| Pause | After | Claude reads | Claude writes | Read by |
|---|---|---|---|---|
| **Skill 1** · normalization | Stage 4 | term, entity and depth packets | `pl_norm_decisions_<topic>`, `pl_term_cache`, `pl_entity_dict` | Stage 5 |
| **Loop A** · delta | Stage 5 / 6.5 | residual words, bias check | more Skill 1 rows | Stage 5 (re-run) |
| **Skill 2** · mapping | Stage 7 | cluster packet + members | `pl_cluster_map_`, `pl_member_rules_`, `pl_segment_overrides_<topic>`, gazetteer rows | Stage 8 |
| **Adjudication** | Stage 8 | leaves no rule decides | `pl_adjudication_<topic>` | Stage 8 |
| **Golden labels** | Stage 8 / C5 | raw names only | `label_*` columns of `pl_golden*_<topic>` | 8.5 / C5.4 |
| **Skill 3** · concepts | C3 | concept cluster packet, unknown entities | `pl_concept_cluster_map_`, `pl_concept_member_rules_`, `pl_concept_overrides_<topic>`, `pl_concept_rules`, `pl_concept_codebook` | C4 |
| **Hint review** | C6.2 | `pl_move_queue` (pending) | approve / reject / pin a concept | `pl_apply_moves()` |

## Skill 1 · Normalization decisions

**Task:** for every candidate term in the packet ([page 04](04-profiling-features.md)), decide what it is, using its numbers
(separation share, cluster η², relevance at and across depths, cross-topic repetition, examples).

| Field | Values |
|---|---|
| `action` | `REMOVE` · `TO_RELATIONSHIP` · `TO_ATTRIBUTE` · `TOPIC_GENERIC` · `KEEP` · `ENTITY_TOKEN` |
| `target` | the relationship or attribute (`VISITOR`, `RECENCY`…) |
| `scope` | `global` (cache, every topic) · topic · provider + depth |

The rule of thumb it applies: a term that **drives** clusters (high separation share) with **no** subtopic signal (low relevance)
is noise or packaging; a term repeated across a provider's topics is boilerplate *or* relationship wording, and the examples tell
which. Terms decided globally go to `pl_term_cache` and are skipped in later topics' packets.

**Entities:** frequent unknown names get a type: `CHAIN` (with the subtopic whose mask replaces it), `OUT_OF_SCOPE` (with its target
topic) or `NOT_ENTITY` (a word, not a name). `pl_entity_dict` holds 1,197 rows (461 chains, 352 out of scope, 384 not entities).

| Global cache | Rows |
|---|---:|
| `REMOVE` | 151 |
| `TO_RELATIONSHIP` | 14 |
| `TO_ATTRIBUTE` | 1 |

Decisions in three topics (Restaurants, Demographics, Travel) together: 951 `REMOVE`, 329 `KEEP`, 95 `TO_RELATIONSHIP`,
78 `TO_ATTRIBUTE`, 56 `ENTITY_TOKEN`, 26 `TOPIC_GENERIC`.

## Skill 2 · Cluster mapping

**Task:** for every cluster in the packet, decide `MAP`, `MAP_WITH_OVERRIDES`, `PATTERN_LEVEL` or `REROUTE`, and write the member
rules and segment overrides that the decision needs ([page 07](07-mapping-wrapper.md)). Inputs per cluster: top c-TF-IDF terms,
10 central and 5 boundary texts, provisional-subtopic and entity mix, homogeneity, out-of-scope and negative shares, relationship mix,
raw example names; for `PATTERN_LEVEL` decisions, every member.

Guidelines it follows:

- a rule is written on the **normalized** text when the words are there, and as a raw-name override only when normalization
  removed the evidence;
- an override fixes a **type**, never one segment;
- `generic_only` for weak evidence (a cuisine word, *coffee*), `always` for frames that must win (a provider frame such as
  *AccountsGraph*);
- brands that recur across topics go to the gazetteer, not to per-topic overrides.

Logged per topic as `skill2_mapping` (clusters, member rules, overrides; Restaurants: 44 clusters → 25 mapped directly, 13 with
overrides, 5 pattern-level, 1 rerouted).

## Adjudication

For router baskets and boundary segments, Claude labels **leaves** in batches: one decision per distinct cleaned leaf
(`leaf → code`, a subtopic id, a topic code such as `MED` / `RET` / `CPG`, or `SKIP`), re-applied by Stage 8 on every run. 11,846
leaves are stored across Consumer, Purchase, Brands, Interests and Intent.

## Golden labels

Claude labels golden samples **blind** (raw segment name, no prediction visible), with `label_subtopic_id` / `label_topic` and a
note; the user spot-checks. Method and results: [evaluation](08-evaluation.md).

## Skill 3 · Concept mapping

Per subtopic: map each concept cluster to **one of that subtopic's own concepts**, mark it as a hint for another subtopic, or
split it with member rules; add dictionary rules for unknown brands and places; propose a **new concept** only when it clears the
floors (≥ 3 providers, ≥ 15 segments). 415 of the 3,803 active concept rules came from Skill 3 ([page 09](09-concepts.md)).

## After the build: the categorizer skill

Once the references were built ([page 11](11-references.md)), the monthly routing decides what its rules are sure of and queues the
rest. The queue is worked by a packaged skill (`marketplace-categorizer`, in the separate `marketplace-pipeline` repository) with
three roles: a **categorizer** that decides batches, a **judge** that QCs another session's batch blind and publishes it if it
passes, and a **curator** that turns published labels into new routing rules. Its settings, rulings and instructions are rows in
`p2_rulebook`, read at the start of every session, which keeps the same principle: decisions are data.
