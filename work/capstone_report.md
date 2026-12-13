
# SEO Content Prioritization Using Explainable Search Intelligence

- **Author:** Aqib Razzaq
- **Lane:** Search Intelligence
- **Repo:** [aqibrazzaq/flyrank-ml-internship](https://github.com/aqibrazzaq/flyrank-ml-internship)
- **Date:** December 13, 2026

## 0. Abstract

This project investigates whether search-performance and content-update signals can help SEO teams prioritize content pages for manual review. It uses the March 2026 FlyRank pseudonymized internship dataset and evaluates 27,801 valid content records. An explainable, manually weighted scoring heuristic combines search visibility, low click-through rate, average search position, and content staleness. Compared with a visibility-only baseline, the weighted ranking achieved a Top-20 overlap of 12 pages and a Spearman rank correlation of 0.9337. The resulting ranked review queue, reason codes, and suggested actions are intended to support human editorial decisions rather than predict future traffic or guarantee SEO improvements.

## 1. Problem framing

### Problem

SEO teams may manage thousands of content pages and have limited time to review every page manually. They need a transparent way to identify which pages deserve attention first.

This project explores how observable search-performance and content-update signals can be combined to create a consistent review-priority ranking.

### Decision Supported

The system supports the decision of which content pages an SEO or editorial team should investigate first.

### Unit of Analysis

One content record representing one website page.

### Output

The project generates:

- An opportunity score for each valid content page.
- A ranked review queue.
- Human-readable reason codes.
- Suggested actions for manual review.

### Human Action

An editor can inspect highly ranked pages, review their search-performance signals and content age, and decide whether to update, investigate, consolidate, or leave a page unchanged.

### Cost of a Wrong Decision

A page may receive a high priority unnecessarily, wasting editorial time. Conversely, a page that deserves attention may receive a lower priority and remain unreviewed.

The score is therefore a recommendation for investigation, not an automatic instruction to change content.

### Why Data Analysis Helps

Search impressions, click-through rate, average search position, and content update age provide observable signals about page visibility and freshness.

Combining these signals into one explainable score can help organize manual reviews more consistently than relying on a single metric.

## 2. Data safety

### Dataset

This project uses the FlyRank pseudonymized internship warehouse dataset.

The analysis uses two primary tables:

- `fact_content_daily_performance`: daily search-performance information.
- `dim_content`: content metadata and update information.

The performance analysis covers March 2026.

### Data Preparation

Daily performance records were aggregated at the content-page level and joined with content metadata.

The analysis initially produced 519,606 aggregated content records. After applying the validity filters, 27,801 records remained for scoring and comparison.

The validity filters excluded records that were unpublished, deleted, future-dated, lacked available Google Search Console data, or had missing March impressions.

### Features Used

The scoring method uses four observable signals:

1. March search impressions.
2. March click-through rate (CTR).
3. March average search position.
4. Days since the last content update.

### Deliberately Excluded Information

Client and content identifiers were used only for joining and grouping records. They were not used as scoring features.

The following information was excluded from public reporting and scoring:

- Client-identifying names and domains.
- Page URLs and titles.
- Raw search queries.
- Pseudonymous identifiers as predictive features.
- Label-derived fields such as `trend_direction` and `trend_pct`.

No future performance outcome was used as a target label.

### Privacy

The reported results use aggregate and non-identifying information. Client names, domains, page URLs, titles, raw queries, and individual content identifiers are not included in the report.

Public artifacts should be checked before publication to ensure that no client-identifying information is exposed.

## 3. Baseline

### Baseline Definition

The baseline ranks content pages using March 2026 search impressions only.

Pages with more impressions receive a higher position in the baseline review queue.

This provides a transparent comparison because search visibility is a simple and directly observable signal that an SEO team might already use when selecting pages for review.

### Comparison Method

The visibility-only baseline was compared with the weighted opportunity ranking using the same 27,801 valid content records.

Both rankings use the same content records and the same Top-20 comparison.

### Baseline Results

The comparison produced:

- Records compared: 27,801.
- Top-20 overlap: 12 out of 20.
- Spearman rank correlation: 0.9337.
- Pages appearing in only one of the two Top-20 lists: 8.

### Interpretation

The baseline and weighted ranking are broadly similar across the full dataset, as indicated by the high rank correlation.

However, the Top-20 overlap shows that adding CTR, search position, and content staleness changes some of the highest-priority review recommendations.

The baseline is a ranking benchmark, not a predictive model.

## 4. Model / analysis

### Approach

This project uses an explainable, manually weighted opportunity-scoring heuristic.

It combines four normalized signals to produce a score for prioritizing content pages for human review.

This is a rule-based scoring method, not a trained predictive machine-learning model.

### Feature List

The scoring method uses:

**1. Search visibility**

March impressions are transformed using `log1p` and normalized. Higher visibility contributes a higher opportunity score.

**2. Low CTR signal**

CTR is clipped to the range from 0 to 1. The low CTR signal is calculated as:

`1 - clipped CTR`

Lower CTR therefore contributes a higher review signal.

**3. Search position**

Average search position is filled with 100 when missing and normalized using:

`1 - ((average position - 1).clip(0, 99) / 99)`

Better average positions receive a higher normalized score.

**4. Content staleness**

Days since the last content update are normalized. Older content receives a higher staleness signal.

### Scoring Weights

The opportunity score is calculated using these manually selected weights:

| Signal | Weight |
|---|---:|
| Search visibility | 0.40 |
| Low CTR | 0.25 |
| Search position | 0.20 |
| Content staleness | 0.15 |
| **Total** | **1.00** |

The weights were selected manually and were not optimized against a future outcome.

### Target or Proxy Definition

There is no verified future-performance target label; the weighted opportunity score is used as a prioritization proxy for manual content review.

### Why This Method Fits

The purpose of the project is to organize a review queue rather than predict a future numerical outcome.

A transparent heuristic makes the contribution of each signal understandable to an editor and avoids presenting an unvalidated score as a trained predictive model.

## 5. Evaluation

### Evaluation Design

The evaluation compares two ranking methods:

- Weighted opportunity-scoring heuristic.
- Visibility-only baseline using March impressions.

Both methods were evaluated on the same 27,801 valid records.

No random train/test split, client-grouped split, or time-based holdout was performed.

This is because the project does not have a verified future outcome label for supervised predictive evaluation. The comparison measures ranking similarity and changes in review priorities, not prediction accuracy.

### Evaluation Metrics

| Metric | Result |
|---|---:|
| Records compared | 27,801 |
| Top-20 overlap | 12 / 20 |
| Spearman rank correlation | 0.9337 |
| Pages differing between Top-20 lists | 8 |

### Results

The Spearman rank correlation of 0.9337 indicates that the two ranking methods are strongly aligned across the evaluated records.

The Top-20 overlap of 12 pages indicates that the weighted heuristic changes some of the highest-priority recommendations compared with using impressions alone.

### Error and Difference Analysis

Because no verified future outcome label is available, false positives, false negatives, precision, recall, and prediction errors cannot be calculated.

The most useful comparison is therefore the difference between the two Top-20 lists.

Eight pages appear in only one of the two Top-20 lists. This shows that adding the additional signals changes the selection of some pages for manual review.

### Data Quality Checks

The final scored dataset contained:

- 27,801 scored records.
- 0 missing opportunity scores.
- 0 duplicate content records.

The evaluation should be interpreted as a ranking comparison, not as evidence of predictive accuracy or business impact.

## 6. Interpretation

### Main Finding

The weighted opportunity ranking is broadly similar to the visibility-only baseline, but it changes some of the highest-priority review recommendations.

This suggests that adding CTR, average search position, and content staleness can affect which pages are selected for investigation.

### What the Top-20 Queue Shows

The Top-20 recommendation queue contains pages with high visibility and high content staleness according to the assigned reason codes.

All 20 pages in the current Top-20 queue received:

- `HIGH_VISIBILITY`
- `STALE_CONTENT`

Their suggested action is to check and update outdated content.

### Reason Codes

The system assigns reason codes using data-based thresholds:

- `HIGH_VISIBILITY`: impressions at or above the 75th percentile.
- `LOW_CTR_REVIEW`: CTR at or below the 25th percentile.
- `STALE_CONTENT`: days since update at or above the 75th percentile.
- `GENERAL_REVIEW`: assigned when none of the other conditions apply.

These codes explain why a page was selected for review.

### Important Interpretation Limits

The high Spearman correlation does not mean that the weighted method is more accurate.

The difference between the two Top-20 lists does not prove that the weighted method will improve traffic or search rankings.

The project does not calculate feature importance from a trained model because no predictive model was trained.

## 7. Recommendation

### Recommended Actions

The ranked queue supports the following review priorities:

**Priority 1: Inspect high-visibility pages**

Review pages with substantial search impressions to understand their current search performance.

**Priority 2: Check outdated content**

Inspect older pages for outdated information, broken references, and missing updates.

**Priority 3: Investigate CTR and search intent**

Where the low CTR reason code is present, review page titles, meta descriptions, and whether the content matches search intent.

**Priority 4: Review search position**

Inspect pages with weaker average positions for relevance, topic coverage, and content usefulness.

### How a FlyRank Editor Could Use the Output

An editor could use the ranked review queue as a starting point for daily or weekly content audits:

1. Open the highest-ranked page in the content management system.
2. Review its search impressions, CTR, and average position.
3. Check whether its information is accurate and up to date.
4. Read the assigned reason codes.
5. Decide whether to update, investigate, consolidate, or make no change.
6. Monitor future performance after any approved changes.

### Confidence

The project demonstrates that the weighted heuristic produces a consistent, explainable ranking and changes some Top-20 selections compared with the visibility-only baseline.

Confidence is limited to the observed March 2026 dataset and the selected scoring rules.

The manually chosen weights have not been validated against future business outcomes.

### Limitations

The opportunity score is a prioritization signal, not a guarantee of improved SEO performance.

The ranking may behave differently across other months, websites, industries, and search conditions.

Human review is required before any content change is made.

## 8. Reproducibility

### Source Code

The analysis and capstone workflow are documented in the project notebook:

`work/notebooks/capstone.ipynb`

Repository:

[https://github.com/aqibrazzaq/flyrank-ml-internship](https://github.com/aqibrazzaq/flyrank-ml-internship)

### Re-running the Analysis

To reproduce the analysis:

1. Clone or download the repository.
2. Open `work/notebooks/capstone.ipynb` in Google Colab or a compatible Jupyter environment.
3. Configure the required Hugging Face access secret in the notebook environment.
4. Run the notebook cells in their documented order.
5. Check the generated scores, baseline comparison, recommendation queue, and figures.

The notebook uses the internship dataset through its configured Hugging Face access workflow.

### Generated Artifacts

The analysis generates:

- `work/figures/opportunity_score_distribution.png`
- `work/figures/reason_code_summary.png`
- A ranked Top-20 recommendation table.
- A baseline comparison summary.
- Data-quality checks.

### Randomness and Evaluation

The scoring and ranking calculations use deterministic transformations and ranking operations. No random train/test split or random seed is used for the reported baseline comparison.

No sealed or blind holdout evaluation is claimed.

### Environment

The notebook requires Python and the libraries used in its analysis, including pandas, NumPy, Matplotlib, and SciPy.

Exact package versions and a complete environment lockfile are not claimed in this report.

For full reproducibility, the notebook and its dependency versions should be preserved alongside the project artifacts.

## 9. Acknowledgments & data credit

This project was completed as part of the FlyRank ML Internship.

Built on the [FlyRank ML Internship dataset](https://flyrank.ai).

I acknowledge FlyRank for providing the internship dataset and project learning environment.
