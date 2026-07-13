# A/B Testing Case Study: Increasing Consultation Bookings at Livspace

An end-to-end A/B testing project covering experiment design, sample size calculation, data simulation, and statistical inference — implemented both from first principles (manual z-test) and validated against `statsmodels`.

> **Note:** Livspace (an interior design marketplace) is used as a realistic business scenario. The experiment data in this notebook is **simulated**, not real production data, in order to demonstrate the complete A/B testing workflow end-to-end.

## Problem Statement

Livspace noticed a large drop-off between users browsing home designs and users booking a free consultation with a designer. User research suggested this was driven by cost uncertainty: users didn't want to commit time to a consultation call without first knowing whether the project would even fit their budget.

**Hypothesis:** Introducing an "Estimated Cost Calculator" earlier in the funnel — right after the homepage, before consultation booking — would build trust and increase the consultation booking rate.

**Current funnel:**
```
Homepage → Browse Designs → Fill Consultation Form → Talk to Designer → Get Price Estimate
```

**Proposed funnel:**
```
Homepage → Estimated Cost Calculator → Browse Designs → Fill Consultation Form → Talk to Designer
```

## What This Project Covers

1. **Experiment Design** — defining the business objective, baseline conversion rate, minimum detectable effect (MDE), significance level, and statistical power; calculating the required sample size using `statsmodels`
2. **Data Simulation** — simulating a randomized, hash-bucketed user assignment and binomial conversion outcomes for Control and Treatment groups
3. **Exploratory Data Analysis** — group-level conversion rates, visualized with 95% confidence intervals
4. **Statistical Testing** — a two-proportion z-test implemented two ways:
   - Manually, from first principles (pooled proportion → standard error → z-score → p-value)
   - Via `statsmodels.stats.proportion.proportions_ztest`, as a correctness check
5. **Confidence Intervals** — quantifying the plausible range of the true lift, not just significance
6. **Business Recommendation** — translating the statistical result into a rollout decision, along with guardrail metrics and caveats (novelty effects, segment analysis, sequential testing risk)

## Key Result

| Metric | Value |
|---|---|
| Control conversion rate | 3.92% |
| Treatment conversion rate | 4.51% |
| Absolute lift | 0.59% |
| Relative lift | ~15% |
| 95% CI (absolute lift) | [0.28%, 0.90%] |
| Z-score | 3.75 |
| P-value | < 0.001 |
| Decision | Reject the null hypothesis — statistically significant improvement |

**Recommendation:** Roll out the Estimated Cost Calculator to all users, subject to monitoring guardrail metrics (consultation-to-sale rate, designer no-show rate) and a novelty-effect check over the following 2-3 weeks.

## Repository Structure

```
.
├── AB_testing.ipynb   # Full analysis notebook
└── README.md
```

## Tech Stack

- Python 3
- `pandas`, `numpy` — data manipulation and simulation
- `scipy.stats` — normal distribution / p-value calculations
- `statsmodels` — power analysis and proportion z-test validation
- `matplotlib`, `seaborn` — visualization

## Running Locally

```bash
git clone <this-repo-url>
cd <repo-folder>
pip install pandas numpy scipy statsmodels matplotlib seaborn jupyter
jupyter notebook AB_testing.ipynb
```

## Skills Demonstrated

- Experiment design & power analysis for proportion metrics
- Statistical hypothesis testing (two-proportion z-test) derived manually and validated against a standard library
- Confidence interval construction and interpretation
- Translating statistical results into a business recommendation with appropriate caveats
