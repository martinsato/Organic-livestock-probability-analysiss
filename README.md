# Certified Organic Livestock — Probability & Sampling Analysis

A descriptive statistics and inferential sampling project examining USDA-reported certified organic livestock counts across U.S. states, built as part of the ALX Data Analytics program.

## Project overview

This project uses empirical probability, distribution analysis, and confidence interval estimation to explore patterns in certified organic livestock production across the United States, comparing 2008 and 2011 records at the state level.

**Objectives:**
- Calculate empirical probabilities directly from observed state-level data
- Visualize and characterize the shape of the 2011 livestock distribution
- Compare population parameters to random sample statistics of varying sizes
- Construct and interpret 95% confidence intervals for the sample mean

## Data source

State-level certified organic livestock counts (beef cows, milk cows, other cows, hogs & pigs, sheep & lambs) for 2008 and 2011, broken out by U.S. Census region (Northeast, Midwest, South, West). Sourced from USDA-published organic agriculture statistics.

50 U.S. states are represented; 4 states have no recorded 2011 livestock data and are treated as missing (not zero) throughout this analysis.

## Repository structure

```
organic-livestock-probability-analysis/
├── README.md
├── data/
│   └── state_organic_livestock_2011.csv     # cleaned 2011 state-level data
├── analysis/
│   └── ANALYSIS.md                           # full methodology, formulas, and findings
└── images/
    └── livestock_distribution_2011.png       # distribution histogram
```

## Methods

All calculations were performed in Google Sheets using built-in statistical functions (`COUNTIF`, `COUNTIFS`, `COUNTA`, `AVERAGE`, `STDEV`, `RAND`) — no external statistical software was used. Full formulas and step-by-step methodology are documented in [`analysis/ANALYSIS.md`](analysis/ANALYSIS.md).

## Key findings

| Metric | Result |
|---|---|
| P(state is in West region) | 26% |
| P(2011 total livestock > 10,000) | 24% |
| P(2011 milk cows between 1,000–10,000) | 26% |
| Distribution shape (2011 total livestock) | Strongly right-skewed |
| Population mean (2011 total livestock, n=46 states) | ≈ 10,703 head |
| Population median | ≈ 2,515 head |

The distribution of certified organic livestock is heavily right-skewed: a small number of states (California, Texas, Wisconsin) account for a disproportionate share of national totals, while most states operate at much smaller scale. This concentration is reflected in sampling behavior — smaller random samples (n=10) produced mean estimates that could swing far from the true population mean, while larger samples (n=25) converged much more closely, with proportionally narrower confidence intervals.

See [`analysis/ANALYSIS.md`](analysis/ANALYSIS.md) for full working, formulas, and interpretation.

## Reproducing this analysis

1. Open `data/state_organic_livestock_2011.csv` in Google Sheets.
2. Follow the formulas documented in `analysis/ANALYSIS.md` for each step (empirical probability, histogram, random sampling, confidence intervals).
3. Note that `RAND()`-based samples are non-deterministic — your sample means and confidence intervals will differ slightly from the illustrative example in this repo, which is expected and part of the learning objective around sampling variability.

## Tools used

Google Sheets · Descriptive & inferential statistics · Data visualization

---
*This project was completed as part of the ALX Data Analytics program. Course-provided exercise instructions and prompts are not reproduced here in line with academic integrity guidelines; this repository contains only my own analysis, formulas, and interpretation.*
