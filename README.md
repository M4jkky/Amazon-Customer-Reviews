# Amazon Customer Reviews — Software 

This repository contains an exploratory analysis of Amazon software product reviews. The main artifact is the Jupyter notebook `amazon_customer_reviews.ipynb`, which loads the Amazon Reviews TSV, performs basic cleaning and feature engineering, and explores ratings, helpful votes, review length, verified purchases, and Vine reviewers.

## Notebook
- `amazon_customer_reviews.ipynb` — full analysis and plots. Key sections:
	- Data loading & cleaning
	- Q1: Verified vs Unverified ratings
	- Q2: Helpfulness of negative reviews (1–2★ vs 3★)
	- Q3: Review length vs rating
	- Q4: Vine vs Non‑Vine reviewer distributions

## Key findings (summary)
- **Q1 — Verified vs Unverified:** Verified purchases show a higher mean rating and make up a large share of the dataset; unverified reviews are more polarized with a higher share of 1★ ratings.
- **Q2 — Helpfulness of negative reviews:** 1★ reviews have a slightly higher median helpful_votes (≈2 vs ≈1) but the difference at the median is small; the effect is stronger in the upper percentiles (75/90/99), meaning a few negative reviews attract most of the engagement.
- **Q3 — Review length and rating:** 1★ reviews have the longest median review length (≈450 chars); 5★ reviews are shorter (≈211) than neutral 3★ (≈367). All rating groups show high variability so review length alone is a weak predictor.
- **Q4 — Vine vs Non‑Vine:** Vine reviews show a different distribution (far fewer 1★, more 4★); the overall mean for Vine is slightly higher, but Vine is a very small subgroup so interpret cautiously.

## Data
- Source (expected): `data/amazon_reviews/amazon_software.tsv` (not included in this repository).

## Limitations
- Exploratory analysis only (no causal claims). Many variables are right‑skewed — medians or log transforms are preferred. Small subgroup sizes (e.g., Vine) make some comparisons fragile.
