# SiteBench (SafeSite Benchmark)

## Problem statement

Safety managers and underwriters need a tool to determine if a particular location is high risk. SiteBench lets them provide a list of locations and see each one's injury rate compared to a benchmark built from established OSHA data. The tool compares the type of location, the number of workers, and the injury rate against similar sites in the OSHA data. For each location, it returns the injury rate compared to the expected rate for similar sites, the peer group it belongs to described in plain English, and a risk level (low, medium, or high) with the rules behind it. This supports safety managers' decisions to audit locations or allocate additional spending, and underwriters' decisions to adjust pricing based on the level of risk. Users can trust the results because every risk level comes with readable reasons, accuracy is measured on sites the model never saw while learning, and the tool states which OSHA data it uses and its known limits.

## Glossary
Definitions in my own words, added as terms come up.

- **Metric:**
- **Benchmark:**
- **Rate:**
- **Clustering:**
- **Interpretable:**

## Data cleaning
Rule 1, keep sites with 100 to 8,760 hours per employee:
Why:

Rule 2, drop sites with more than 2x as many recordable cases as average employees:
Why:

## Glossary additions
- **Feature:**
- **Target:**
- **Data dictionary:**
- **TRIR:**
- **DART:**
- **Outlier:**
- **Training / validation / test set:**
- **Data leakage:**

## Phase 3 results: decision tree (validation set)
Risk levels from training percentiles: low < 1.67, medium 1.67 to 11.28, high >= 11.28 (top 10%).
Scores below are for the high-risk class. Base rate: 10% of sites are high risk.

| Model | Leaves | Sites flagged high | High recall | High precision | F1 | F2 |
|---|---|---|---|---|---|---|
| Depth 5, default rule | 32 | 0.5% | 4.3% | 85.5% | 0.08 | 0.05 |
| Depth 5, class_weight balanced | n/a | 19.3% | 40.0% | 20.9% | 0.27 | 0.34 |
| Depth 5, high if P(high) >= 0.15 | 32 | 14.6% | 29.8% | 20.6% | 0.24 | 0.27 |
| Depth 5 + pruning (alpha 0.0005), high if P(high) >= 0.15 | 17 | about 17% | 33.3% | 19.7% | 0.25 | 0.29 |

Profile-only features limit how well any model can separate high-risk sites; a flag is a screening signal, not a verdict.

### Phase 3 final model (credible TRIR target, validation set)
| Model | Leaves | Sites flagged high | High recall | High precision | F1 | F2 |
|---|---|---|---|---|---|---|
| Depth 5 + pruning (alpha 0.0005), credible TRIR (K = 200,000), high if P(high) >= 0.15 | 13 | 10.1% | 42.1% | 41.5% | 0.42 | 0.42 |

Not directly comparable to the earlier rows: the target changed from raw TRIR to credible TRIR.

## Phase 4: Clustering

1. K-means sorts sites into groups of similar sites. There's no target, because nobody provides the correct group for each site, so the groups have to be judged by how tight, sensible, and useful they are.

2. Without the log transform, a few giant sites with thousands of employees were so far from everyone else that k-means spent whole clusters on them. Taking the log of headcount means doubling a site's size counts the same at any size, which balanced the groups.

3. One-hot industry columns treat every pair of industries as equally different, and in my test they barely affected the clusters. Instead, I gave each site one number: its industry's average injury rate. That let industries with similar risk group together.

4. I chose 4 groups. The elbow was at 4: after that, each extra cluster helped about half as much. Silhouette scores were low at every k (about 0.25 to 0.29), meaning sites spread out continuously instead of forming crisp clumps. But the 4 groups still differ in what matters: the share of high-rate sites ranges from 3.9% to 17.2%. The groups are: mid-size, full-time sites in lower-injury industries; mid-size sites in higher-injury industries; small, full-time sites; and small, part-time-heavy retail and food service sites.

5. Hierarchical clustering found the higher-injury industry group almost exactly (98% overlap), but drew the other boundaries differently, so that group is the most reliable. Adding each site's peer group to the Phase 2 model lowered the median miss from 1.772 to 1.649. The model is linear and only had raw headcount, so it couldn't capture size bands or combinations like small, part-time, and high-hazard. The peer groups gave it both. Log headcount alone got most of the gain (1.666), but the peer groups did slightly better and are easier to explain.

### Phase 4 glossary
- **Clustering:**
- **Unsupervised learning:**
- **K-means:**
- **K-means++:**
- **Local minimum:**
- **Convergence:**
- **Inertia:**
- **Elbow method:**
- **Silhouette score:**
- **Hierarchical clustering:**
- **Feature engineering:**
