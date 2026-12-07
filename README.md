# A/B Test Analysis: Old vs New Landing Page

An analysis of a real A/B test in Python: data checks, significance, confidence interval and test power, ending in a plain-English ship / don't-ship decision.

> **Part of a three-project experimentation series:** [1. Find the problem: funnel teardown](https://github.com/IslaHaoues/babbel-funnel-teardown) → [2. Test a fix: live A/B test](https://github.com/IslaHaoues/parlivo_ab_test) → **3. Read the result: A/B test analysis** (this one) · [All projects](https://github.com/IslaHaoues)

**Decision: don't ship the new page.** It converted slightly worse (11.88% vs 12.04%), the difference isn't statistically significant, and the best plausible uplift is under 1%.

- **Memo:** [AB-Test-Result-Memo.pdf](AB-Test-Result-Memo.pdf) (the short decision memo for a non-technical reader)
- **Notebook:** [landing_page_ab_test_analysis.ipynb](landing_page_ab_test_analysis.ipynb) (every step, with code)

## The problem

An online store tested a new landing page against its old one. The question: should the new page replace the old one?

## The data

The public Kaggle dataset [A/B testing (ab_data.csv)](https://www.kaggle.com/zhangluyuan/ab-testing): 294,478 rows, one per user visit, from 2 to 24 January 2017. Each row has a user ID, a timestamp, the assigned group (control or treatment), the page shown (old or new) and whether the user converted (1 or 0).

## What I did

1. **Checked the data before trusting it.** No missing values. 3,893 rows (1.3%) showed a user the other group's page, so I removed them. One user appeared twice, so I kept their first visit. That left 290,584 users.
2. **Checked the split (sample ratio mismatch).** 50.006% vs 49.994%. A chi-square test gave p = 0.95, so the random assignment worked.
3. **Measured the result:** conversion by group, the absolute difference and the relative uplift.
4. **Tested significance** with a two-sided two-proportion z-test.
5. **Calculated a 95% confidence interval** for the difference, to see how big the real effect could be.
6. **Checked the test's power:** the smallest effect it could reliably detect (minimum detectable effect).

## Results

| | Control (old page) | Treatment (new page) |
| --- | --- | --- |
| Users | 145,274 | 145,310 |
| Conversions | 17,489 | 17,264 |
| Conversion rate | 12.04% | 11.88% |

| Measure | Value |
| --- | --- |
| Difference | −0.16 percentage points (−1.31% relative) |
| Significance | z = −1.31, p = 0.19 (not significant at 5%) |
| 95% confidence interval | −0.39 to +0.08 points (−3.3% to +0.6% relative) |
| Minimum detectable effect | 0.34 points (2.8% relative), at 5% significance and 80% power |

**What it means:** the test could catch a 2.8% improvement, and the confidence interval caps the new page's best case under 1%. So this is a real "no meaningful difference", not a test that was too small.

## What I would do next

- Keep the old page, and spend the next test on a bolder change with a chance of moving conversion by more than 2.8%.
- Investigate why 1.3% of users saw the wrong page before running another test.
- Avoid slicing the data afterwards to find a segment where the new page "won", which would likely be a false positive.

## Limitations

The dataset doesn't say what changed between the pages or what a conversion is, and it has no revenue data, so the decision rests on conversion rate alone.

## How to run it

1. Download `ab_data.csv` from the Kaggle link above (it isn't included in this repository).
2. Open the notebook in Google Colab, upload `ab_data.csv`, then choose **Runtime → Run all**.
