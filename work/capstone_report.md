# Ranking Pages for Human Refresh Review

- **Author:** Eslam Reda
- **Lane:** Refresh / Content Opportunity
- **Repo:** https://github.com/eslam12o/flyrank-ml-internship-starter
- **Date:** 2026-12-21

## 0. Abstract

Which existing pages should an editor review first when time is limited? I used the bundled anonymized FlyRank teaching slice of 30,000 pages from 32 pseudonymous clients, with prior-30-day signals as features and a greater-than-20% impressions decline in the next 30 days as the observed proxy label. I compared a transparent baseline with logistic regression, random forest and histogram gradient boosting under a grouped-by-client holdout. On seven unseen clients, histogram gradient boosting measured ROC-AUC 0.6616 and Precision@100 0.70 versus 0.5230 and 0.52 for the baseline, against a 51.1% test base rate. The output is a demand-guarded, human-reviewed refresh queue for decision-support, not evidence that refreshing causes recovery.

## 1. Problem framing

The decision is editor queue order under limited time. One row is one anonymized page. The output is a score, action tier and reason codes. A false positive costs review time; a false negative can leave a valuable page unexamined. ML helps because staleness, prior demand, prior CTR, age and content metadata interact non-linearly.

## 2. Data safety

Bundled CSV only: 30,000 pages, 32 pseudonymous clients, trailing 90-day export. Features come from the previous 30 days and static metadata. Excluded: `trend_direction`, `trend_pct`, all `*_last_30d`, overlapping 90-day totals/rates/tiers, IDs as features, and provider/model context. `client_id` is grouping only. The gated warehouse was not accessed. No client names, URLs or private queries appear in the work.

## 3. Baseline

Transparent score: 40% staleness percentile + 35% prior-demand percentile + 25% weak prior-CTR percentile. On the grouped test clients it measured ROC-AUC 0.5230, average precision 0.5117 and Precision@100 0.52, close to the 51.1% base rate. That weak transfer is reported as measured.

## 4. Model / analysis

Histogram gradient boosting, seed 42, with median/mode imputation, missingness indicators and one-hot categoricals. Features: days since update, content age, log prior-30-day impressions/clicks/sessions, prior CTR where prior impressions are at least 100, search volume, competition, CPC, word/character count, content type, intent and competition level. Target: observed impressions decline greater than 20% in the label window.

## 5. Evaluation

Grouped-by-client holdout: 23,837 train rows from 25 clients; 6,163 test rows from 7 unseen clients; test base rate 51.1%.

| Method | ROC-AUC | Average precision | Precision@20 | Precision@100 | Precision@500 | Precision@1000 |
|---|---:|---:|---:|---:|---:|---:|
| Logistic regression | 0.6467 | 0.6225 | 0.80 | 0.77 | 0.666 | 0.650 |
| Random forest | 0.6715 | 0.6269 | 0.70 | 0.56 | 0.628 | 0.674 |
| Histogram gradient boosting | 0.6616 | 0.6254 | 0.80 | 0.70 | 0.668 | 0.651 |
| Transparent baseline | 0.5230 | 0.5117 | 0.55 | 0.52 | 0.478 | 0.464 |

A random row split gave HGB ROC-AUC 0.7942 and Precision@100 0.99, but clients overlap across sides, so it is an optimistic contrast only. Error inspection showed the unguarded operational queue surfaced very low-demand pages; the playbook therefore requires at least 100 prior impressions for action tiers.

## 6. Interpretation

The model concentrates observed decliners in a small review queue better than the baseline on unseen clients. Permutation importance in ML-08 is directional model association, not causal evidence. The main surprise was how poorly the transparent baseline transferred across clients and how strongly low-demand pages can dominate an unguarded score.

## 7. Recommendation

Review eligible ranks 1–100 first, especially high prior demand with weak prior CTR. Work ranks 101–1000 after human checks for accuracy, intent, seasonality, internal links and recent updates. Monitor low-demand pages. Never automate publishing, deletion, redirects, bulk title changes or causal client claims from this score. Revalidate on the next export before wider use.

## 8. Reproducibility

Install `requirements.txt`, then run `work/notebooks/w05_model.ipynb`, `w06_validation_audit.ipynb`, `w07_action_playbook.ipynb`, and `capstone.ipynb` top to bottom. Seed: 42. Metrics receipts: `work/outputs/ml08_model_metrics.json`, `ml09_validation_metrics.json`, `ml10_playbook_summary.json`, `capstone_metrics.json`. Figure: `work/figures/capstone_model_vs_baseline.png`.

## 9. Acknowledgments & data credit

Built on the FlyRank ML Internship dataset: https://flyrank.ai
