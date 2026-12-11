# Stages 6–7 · Embeddings, clustering and cluster profiles

**Notebook:** `notebooks/data_marketplace_claude.ipynb`, cells 6.1–7.3 · **Concept-level twin:** Stage C3 in `notebooks/data_marketplace_concepts.ipynb` (end of this page)

## Why

After Stage 5 every pattern has been rewritten into a short, provider-neutral text: brand names typed into their format
("Olive Garden" → *casual family dining chain*), boilerplate removed, relationship and attribute words moved out of the text.
What remains says *what the audience is*. Stage 6 groups these texts by meaning so that a reviewer (Skill 2) decides
**a few dozen clusters per topic instead of tens of thousands of segments**, and Stage 7 writes each cluster up so it can be
decided without reading its members.

The design goal is asymmetric: **a cluster that mixes two subtopics is expensive** (one decision would mislabel part of it),
**a subtopic split over several clusters is cheap** (Skill 2 simply maps them to the same subtopic). Every parameter below leans
toward over-splitting.

## 6.2 · Clustering units

The unit is one distinct **word set** from Stage 5 (`canon_text`, the sorted set of words), not a segment:

| | Demographics (example run) |
|---|---|
| Segments | 28,771 |
| Stage 5 normalized patterns | 10,684 |
| **Clustering units** | **10,667** |

- ID-type and channel copies of the same audience were already merged in Stage 2, and identical texts from different providers merge here.
- Customer ("Y") and non-customer ("N") versions of an audience share a unit. The negative flag stays on the pattern and is used
  later for the relationship, not for clustering.
- Each unit carries what the profile needs: segment count, providers, example names, the provisional subtopic from Stage 0
  (segment-weighted mode), entity hint, out-of-scope share, negative share, relationship mix.

## 6.3 · Embedding

| Setting | Value | Why |
|---|---|---|
| Model | `sentence-transformers/all-MiniLM-L6-v2` | small and fast, good on short phrases; runs in Colab without a GPU |
| Vector | 384 dimensions, L2-normalized | cosine similarity = dot product |
| Batch | 128 | |
| Fallback | TF-IDF word 1–2-grams + char_wb 3–5-grams → TruncatedSVD (≤ 128 dims) → L2-normalize | only if the model cannot load; the run is then flagged, because Phase 2 must re-embed new segments with the same model |
| Unit weight | `w = ln(1 + n_segments)` | large units pull centroids but cannot dominate them |

The same model later builds the similarity index the monthly run uses (`p2_embeddings`, see [references](11-references.md)),
so a new segment's text lands in the same space the clusters were found in.

## 6.4 · Choosing k and clustering

**Algorithm:** k-means on the normalized vectors (spherical k-means in practice: on unit vectors squared Euclidean distance is
`2 − 2·cos`), `n_init = 10`, sample weights `w`.

**k scan:** `k ∈ [2·S, 4·S]` in steps of 2, where `S` is the number of subtopics in the topic's manual.
For each k: silhouette with cosine distance on a sample of up to 5,000 units (seed 0). The k with the **highest silhouette** wins.
The lower bound `2·S` is the over-splitting rule above: never fewer than two clusters per subtopic.

**Stability:** three runs at the chosen k (seeds 0, 1, 2); stability = mean adjusted Rand index (ARI) of runs 1 and 2 against
run 0. The run with the lowest inertia is kept.

**Distance to centroid:** `d = 1 − x·ĉ` with `ĉ` the re-normalized centroid. Used to pick representative (closest) and boundary
(farthest) members, and saved per cluster as the 90th percentile of member distances.

### Reading the silhouette

Silhouettes are low in absolute terms (0.09–0.20): the texts are short, many audiences differ by one word, and in 384
dimensions cosine distances bunch together. The silhouette is used **only to compare k within one topic**, never as a quality
bar. Quality is judged on homogeneity (7.1), on Skill 2's review of every cluster, and finally on the held-out golden sample
([evaluation](08-evaluation.md)).

## 6.5 · Bias re-check (Loop A)

Clustering can be driven by a word that has nothing to do with subtopics (a provider's boilerplate, a format word).
Stage 6.5 measures, for every word in the vocabulary, two weighted η² values over the binary unit × word matrix `X`:

```
                Σ_g  W_g · (p_g − p)²
η²(word; G) =  ─────────────────────        p   = weighted share of units containing the word
                    p · (1 − p)              p_g = the same share inside group g,  W_g = weight share of group g
```

- `cluster_eta2` — groups = the new clusters (how much the word separates clusters)
- `subtopic_relevance` — groups = the provisional subtopics from Stage 0 (how much it separates subtopics)

A word is a **Loop A candidate** when it appears in ≥ 3 units, `cluster_eta2 ≥ 0.30`, `subtopic_relevance < 0.10`, and it is not a
mask word introduced by Stage 5. Candidates are **reported, not removed**: a cuisine word can legitimately create a useful
sub-group. Real boilerplate goes back to Skill 1 as a small delta packet, and Stages 5–7 are re-run.

Demographics example: 2,216 words, 13 candidates, led by *segmentation* (η² 0.99 on clusters, 0.02 on subtopics) and
*b2b* (0.94 / 0.07): words that split clusters by provider family rather than by meaning.

Router baskets (below) skip this check: their unit × vocabulary matrix is too large, and clustering is only a fallback there.

## 7.1 · Cluster profiles → the Skill 2 packet

One row per cluster, everything Skill 2 needs to name it without reading the members:

| Field | How it is computed |
|---|---|
| `n_units`, `n_segments`, `n_patterns`, `n_providers` | counts over members |
| `top_terms` | 8 words by class-based TF-IDF: `score(t, c) = (tf(t,c) / Σ tf(·,c)) · ln(1 + K / df(t))`, with `tf` segment-weighted and `df` = number of clusters containing `t` |
| `representative` | the 10 members closest to the centroid, with segment counts |
| `boundary` | the 5 farthest members (clusters with more than 10 units) |
| `provisional_mix`, `entity_hint_mix` | top 3 provisional subtopics / entity formats with segment-weighted shares |
| `homogeneity` | the larger of the two top shares; **homogeneous** when ≥ 0.80 |
| `out_of_scope_share`, `target_topic_top` | how much of the cluster Stage 0 flagged as belonging to another topic, and where to |
| `negative_share`, `relationship_mix` | share of non-customer audiences, top relationships |
| `example_names` | raw segment names, one per provider (up to 6) |

Clusters are sent to Skill 2 in batches of 40. `pl_skill2_members_<topic>` lists every member, so Skill 2 can decide
**inside** a mixed cluster (member rules) instead of mislabelling it as a whole.

## 7.2 · Saved tables

| Table | One row per |
|---|---|
| `pl_s6_cluster_units_<topic>` | unit → cluster, distance to centroid |
| `pl_s6_kscan_<topic>` | k tried: silhouette, inertia, chosen flag, embedding used |
| `pl_s6_bias_check_<topic>` | word: units, cluster η², subtopic relevance, Loop A flag |
| `pl_skill2_packet_<topic>` | cluster profile (7.1) + batch number |
| `pl_skill2_members_<topic>` | cluster member |
| `pl_s6_centroids_<topic>` | cluster: centroid vector, p90 member distance, size, k, embedding |

The centroids and their p90 distances were saved so that a later run can embed a new text with the same model and place it in
the nearest cluster when it falls within that cluster's p90 distance.

## 7.3 · Refresh round

Re-running a topic (new month, changed manual) re-clusters everything, and cluster IDs change. Instead of a new Skill 2 pass,
7.3 transfers the old decisions by majority vote of each new cluster's previously decided segments:

| Old decision | Kept when | Otherwise |
|---|---|---|
| `MAP`, `MAP_WITH_OVERRIDES` | ≥ 50 % of the new cluster was decided before **and** ≥ 60 % of those came from one old cluster | `PATTERN_LEVEL` (member rules and overrides decide, old subtopic as fallback, confidence ≤ 0.55) |
| `REROUTE` | coverage ≥ 50 % and majority ≥ 80 % | `PATTERN_LEVEL` |
| — (cluster made only of new segments) | | `PATTERN_LEVEL` with the topic's generic subtopic, confidence 0.4 |

The previous map and wrapper are backed up once (`*_pre_refresh`). Demographics refresh, pass 2: 28 clusters → 11 `MAP`,
6 `MAP_WITH_OVERRIDES`, 11 `PATTERN_LEVEL`; 21,154 own segments and 7,617 routed in from other topics.

## Results by topic (last run of each)

| Topic | Units | k | Silhouette | Stability (ARI) | Homogeneous clusters | Segments in homogeneous clusters | Loop A candidates |
|---|---:|---:|---:|---:|---:|---:|---:|
| Automotive | 5,449 | 40 | 0.171 | 0.74 | 23 | 82 % | 15 |
| B2B & Business | 52,296 | 58 | 0.115 | 0.73 | 14 | 26 % | 33 |
| CPG & Grocery | 29,650 | 76 | 0.116 | 0.66 | 48 | 55 % | 72 |
| Demographics | 10,667 | 28 | 0.156 | 0.78 | 15 | 50 % | 13 |
| Education | 1,637 | 48 | 0.173 | 0.73 | 7 | 26 % | 43 |
| Finance & Insurance | 5,125 | 52 | 0.158 | 0.64 | 21 | 46 % | 43 |
| Geography & Location | 14,405 | 26 | 0.182 | 0.82 | 6 | 68 % | 26 |
| Healthcare & HCP | 9,119 | 56 | 0.163 | 0.62 | 14 | 21 % | 38 |
| Interests & Lifestyle | 15,671 | 44 | 0.138 | 0.74 | 7 | 14 % | 36 |
| Media, TV & Entertainment | 54,580 | 36 | 0.092 | 0.65 | 7 | 19 % | 19 |
| Politics & Civic | 2,656 | 30 | 0.163 | 0.75 | 10 | 86 % | 18 |
| Real Estate | 1,005 | 28 | 0.192 | 0.58 | 5 | 16 % | 24 |
| Restaurants & Dining | 1,615 | 42 | 0.195 | 0.58 | 23 | 65 % | 24 |
| Retail & Shopping | 14,349 | 72 | 0.128 | 0.71 | 22 | 48 % | 45 |
| Sports | 5,367 | 76 | 0.160 | 0.64 | 38 | 57 % | 52 |
| Technology & Computing | 13,170 | 50 | 0.112 | 0.65 | 28 | 66 % | 15 |
| Travel | 3,183 | 52 | 0.167 | 0.64 | 32 | 66 % | 22 |

Source: `pl_stage_log`, stage `stage6_7_clustering_profiles`, latest row per topic.

**Router baskets.** Five marketplace categories are not subjects but mixtures (Brands & Brand Affinity, Industry & Firmographics,
Intent / In-Market, Purchase & Transactional, Consumer). Their segments are routed to subject topics by vocabulary, gazetteer and
adjudicated leaves; clustering runs only as a fallback with k = 8, and no cluster is expected to be homogeneous:

| Basket | Units | Silhouette | Stability (ARI) |
|---|---:|---:|---:|
| Brands & Brand Affinity | 6,397 | 0.171 | 0.86 |
| Consumer | 2,788 | 0.102 | 0.65 |
| Industry & Firmographics | 24,450 | 0.173 | 0.69 |
| Intent / In-Market | 4,223 | 0.136 | 0.94 |
| Purchase & Transactional | 4,406 | 0.125 | 0.70 |

**What the numbers say**
- A low homogeneous share does not mean poor labels: in broad topics (Media, Interests, Healthcare) clusters group by
  theme across subtopics on purpose, and Skill 2 splits them with member rules. The held-out accuracy is the judge.
- Stability between 0.58 and 0.82 means the cluster *boundaries* move between seeds while the cores stay; this is one more reason the
  method over-splits and relies on Skill 2 rather than on any single partition.

## The same method one level down: concept clustering (Stage C3)

| | Subtopics (Stage 6) | Concepts (Stage C3) |
|---|---|---|
| Clustered | all units of one topic | only segments the entity dictionary (C2) did not decide, **within each subtopic** |
| Unit | distinct word set | (subtopic, normalized text) |
| k range | 2 × to 4 × subtopics | 1 × to 3 × the subtopic's specific concepts (general `-C90` excluded), capped at units − 1 |
| Too small to split | | < 6 units or only one concept → one cluster, read whole by Skill 3 |
| Model, weights, silhouette, ARI | same | same; silhouette sample ≤ 4,000 |
| Extra | | concept definitions are embedded too, so each cluster gets a suggested concept from its own subtopic |

Technology & Computing example: 3,301 undecided segments → 2,506 units; per subtopic k from 8 (TC03, 52 units) to 48 (TC02, 349
units), silhouettes 0.08–0.32. Details in [concepts](09-concepts.md).
