# Glossary

| Term | Meaning | Page |
|---|---|---|
| **Adjudication** | Claude's decision for one cleaned leaf (`leaf → subtopic / topic code / SKIP`), stored in `pl_adjudication_<topic>` and re-applied by Stage 8 | [07](07-mapping-wrapper.md) |
| **Audience** | a distinct normalized path; the ID-type copies of one segment count as one audience | [11](11-references.md) |
| **Basket** (router basket) | a v4 category that describes how data was sold, not what it is (*Other, Industry & Firmographics, Brands, Intent, Purchase, Consumer*); its segments are routed to subject topics | [01](01-data.md), [02](02-topics.md) |
| **`canon_text`** | the sorted set of words left after normalization; patterns with the same set and polarity merge | [05](05-normalization.md) |
| **Carry-over** | refresh rule: an own segment keeps its previous decision unless a rule or override decides it now | [07](07-mapping-wrapper.md) |
| **c-TF-IDF** | class-based TF-IDF: the terms that characterize a cluster against the others | [06](06-embeddings-clustering.md) |
| **Concept** | the level under a subtopic that a buyer browses (*Luxury hotel guests*); every subtopic has a General concept `-C90` | [09](09-concepts.md) |
| **`concept_text` / `embed_norm`** | the last meaning levels of the raw path, without provider, ID, geography and signal words; `embed_norm` is the concept clustering unit | [09](09-concepts.md) |
| **Depth columns** | `d0, d1, d2, d3, d4_plus, leaf`: a cleaned path split by position | [03](03-cleaning-patterns.md) |
| **`embed_text`** | depth-free, de-duplicated words of a normalized pattern; the text Stage 6 embeds | [05](05-normalization.md) |
| **Entity-like depth** | a provider × depth where values are mostly unique (`singleton_share ≥ 0.5`): names live there | [04](04-profiling-features.md) |
| **η² (eta squared)** | share of a binary feature's variance explained by a grouping (clusters or subtopics), 0–1 | [04](04-profiling-features.md) |
| **Facet** | a cross-cutting tag (*Luxury, Budget, Family, Frequent…*), multi-valued, not a concept | [09](09-concepts.md) |
| **Frame** | a big mixed node (≥ 100 audiences, < 60 % one topic) that v5 always skips (*interest, tv, usa*) | [11](11-references.md) |
| **Gazetteer** | `pl_brand_gazetteer`, brand → topic / subtopic, turned into segment overrides in four path forms | [07](07-mapping-wrapper.md) |
| **General subtopic** | `-90` / `-99` ids: clearly in the topic, no specific subtopic | [02](02-topics.md) |
| **Golden sample** | a stratified, seeded sample labelled blind by Claude; sample 1 tunes, sample 2 (or 3) measures | [08](08-evaluation.md) |
| **Hint** | a concept-level signal that a segment belongs to another subtopic; moved only after review | [09](09-concepts.md) |
| **Ledger** | `p2_ledger`, the answer key: one row per labelled segment | [11](11-references.md) |
| **Loop A** | the check for words that survive normalization or drive clusters without subtopic signal; sent back to Skill 1 as a delta | [05](05-normalization.md), [06](06-embeddings-clustering.md) |
| **LOPO** | leave-one-provider-out: a provider's own contribution is removed before its segments are routed | [08](08-evaluation.md), [11](11-references.md) |
| **Manual** | a topic's hand-written subtopics, out-of-scope rules, relationships, attributes and guards | [02](02-topics.md) |
| **Mask** | the words a typed name is replaced with (*McDonald's → quick service fast food chain*) | [05](05-normalization.md) |
| **Member rule** | Skill 2's ordered word rule (`any / all / none` tokens) on normalized text | [07](07-mapping-wrapper.md) |
| **Memory key** | a provider-free path prefix, path suffix or concept text with its label distribution | [11](11-references.md) |
| **No bounce-back** | refresh rule: a segment another topic sent here stays here unless an explicit override sends it back | [07](07-mapping-wrapper.md) |
| **Node** | a normalized level text, with the topic distribution of the audiences that use it | [11](11-references.md) |
| **Normalized pattern** | patterns from any provider with the same `canon_text` and polarity; the Stage 6 clustering unit | [05](05-normalization.md) |
| **Out of scope** | a segment flagged by a manual or entity as belonging to another topic, with its target | [02](02-topics.md) |
| **Pattern** | one provider's segments that differ only by ID type or channel (`MD5(provider \| name_norm \| leaf_flag)`) | [03](03-cleaning-patterns.md) |
| **Provisional subtopic** | the Stage 0 manual label; the yardstick for relevance and homogeneity, not the answer | [02](02-topics.md) |
| **Relationship** | how the audience relates to the subject: visitor, customer, intender, loyal, lapsed, non-customer… | [02](02-topics.md), [07](07-mapping-wrapper.md) |
| **Rulebook** | `p2_rulebook`, every rule and decision in one format with its match method and measured reliability | [11](11-references.md) |
| **Segment override** | Skill 2's regex on the raw name, `always` or `generic_only` | [07](07-mapping-wrapper.md) |
| **Signal** | the kind of evidence: Visited, Purchased, Intent, Interest, Loyal, Lapsed, Non-customer | [09](09-concepts.md) |
| **Skill 1 / 2 / 3** | Claude's pauses: normalization decisions, cluster mapping, concept mapping | [10](10-claude-skills.md) |
| **v4 / v5** | the original header maps that gave the starting topics / the evidence-based topic map built in Part 1 | [01](01-data.md), [11](11-references.md) |
| **Wrapper** | `pl_wrapper_<topic>`: the final per-segment output of a topic | [07](07-mapping-wrapper.md) |
