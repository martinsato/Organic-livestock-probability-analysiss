# Analysis: Certified Organic Livestock — Probability & Sampling

## 1. Empirical probability

Empirical probability is calculated directly from observed data, rather than from a theoretical model:

**P(event) = count of favorable outcomes ÷ total outcomes observed**

Using the 50-state dataset (`COUNTA` on the State column as the denominator, so states with missing values for a given metric are correctly counted as *not* satisfying the condition rather than excluded from the population):

| Question | Formula | Result |
|---|---|---|
| P(state is in West region) | `=COUNTIF(Region_range,"West")/COUNTA(State_range)` | 13/50 = **26%** |
| P(2011 total livestock > 10,000) | `=COUNTIF(Total2011_range,">10000")/COUNTA(State_range)` | 12/50 = **24%** |
| P(2011 milk cows between 1,000–10,000 inclusive) | `=COUNTIFS(Milk2011_range,">=1000",Milk2011_range,"<=10000")/COUNTA(State_range)` | 13/50 = **26%** |

**Interpretation:**
- **West region (26%):** About 1 in 4 states in the dataset is in the West — a meaningful presence, though the majority of certified organic livestock states fall in the South, Midwest, and Northeast combined.
- **Total livestock > 10,000 (24%):** Only about a quarter of states report more than 10,000 head, indicating organic livestock production is concentrated in a minority of higher-volume states.
- **Milk cows 1,000–10,000 (26%):** About a quarter of states fall in this "mid-range" band, useful for segmenting states into small/mid/large producers in further analysis.

## 2. Distribution of 2011 total livestock

![Distribution of 2011 total livestock](../images/livestock_distribution_2011.png)

**Bin counts** (built with `=FREQUENCY(range, {2000;4000;6000;8000;10000;15000;20000;30000;50000;90000})`):

| Bin (head) | # states |
|---|---|
| 0–2,000 | 19 |
| 2,000–4,000 | 7 |
| 4,000–6,000 | 3 |
| 6,000–8,000 | 2 |
| 8,000–10,000 | 3 |
| 10,000–15,000 | 4 |
| 15,000–20,000 | 0 |
| 20,000–30,000 | 4 |
| 30,000–50,000 | 1 |
| 50,000–90,000 | 3 |

**Shape:** Strongly **right-skewed**. Mean (≈10,703) sits well above the median (≈2,515) — a classic sign that a handful of high-value states (California: 81,831; Texas: 76,142; Wisconsin: 62,235) are pulling the mean upward. Nearly 40% of states have fewer than 2,000 head.

**Why this matters:** Skewness like this is common in agricultural and economic count data, where production naturally clusters in regions with favorable land, climate, or infrastructure. It also means the **mean is a less representative "typical value"** here than the median — any summary that reports only the mean risks overstating a "typical" state's organic livestock output.

## 3. Population vs. sample

**Population:** the 46 states with recorded 2011 data. Population mean ≈ **10,703**.

**Sampling method:**
1. Assign each state a random number: `=RAND()` in a helper column.
2. Sort the data range by that column.
3. **Copy → Paste Special → Values only** over the sorted random column immediately (since `RAND()` recalculates on every edit, freezing the values prevents the sample from silently changing).
4. Take the first 10 rows as Sample A; repeat the process independently for a fresh Sample B of 25 rows.

**Illustrative results** (your actual sample will differ — this is expected):

| | Sample mean | Population mean | Difference |
|---|---|---|---|
| n = 10 | 14,708.50 | 10,703.33 | +4,005 |
| n = 25 | 10,806.44 | 10,703.33 | +103 |

**Why the sample mean differs from the population mean:** any random sample only captures a subset of the population's variability. With a skewed distribution like this one, a small sample has a real chance of over- or under-representing the handful of large-value states, pulling its mean away from the true population mean. This is **sampling error** — a normal, expected consequence of sampling rather than a mistake. Larger samples reduce (but don't eliminate) this error, since they average out extreme values more effectively.

## 4. Confidence interval & margin of error (95%, Z = 1.96)

| Statistic | Formula |
|---|---|
| Sample mean | `=AVERAGE(range)` |
| Sample standard deviation | `=STDEV(range)` |
| Standard error | `=STDEV(range)/SQRT(COUNT(range))` |
| Margin of error | `=1.96*SE_cell` |
| Lower bound | `=mean_cell - moe_cell` |
| Upper bound | `=mean_cell + moe_cell` |

**Illustrative results:**

| | n = 10 | n = 25 |
|---|---|---|
| Sample mean | 14,708.50 | 10,806.44 |
| Sample std dev | 23,732.10 | 16,884.97 |
| Standard error | 7,504.75 | 3,376.99 |
| Margin of error | 14,709.31 | 6,618.91 |
| 95% CI | (−0.81, 29,417.81) | (4,187.53, 17,425.35) |

**What changed:** the confidence interval roughly halved in width from n=10 to n=25. The n=10 interval is so wide it barely rules out zero — not very actionable. The n=25 interval is tighter and centers much closer to the true population mean.

## 5. Interpretation

- **Population vs. sample:** The population is the complete set of 46 states with usable 2011 data. A sample is a smaller, randomly selected subset used to estimate population characteristics without measuring every state.
- **What 95% confidence means:** If this random sampling process were repeated many times, about 95% of the resulting confidence intervals would contain the true population mean. It describes the long-run reliability of the *method*, not the probability that this one interval is correct.
- **Margin of error:** Indicates how much uncertainty surrounds the point estimate. A smaller margin (n=25: ±6,619) reflects a more precise estimate than a larger margin (n=10: ±14,709).
- **Why larger samples narrow the interval:** Standard error = std dev ÷ √n. As sample size grows, standard error shrinks, which directly shrinks the margin of error (margin = 1.96 × SE). Larger samples also dilute the influence of any single extreme value on the mean.
- **Role of the Z-score (1.96):** 1.96 marks the boundary that captures the middle 95% of a normal distribution. It converts standard error into a margin corresponding to a chosen confidence level — a 99% confidence level would use Z ≈ 2.576, producing a *wider* interval, since greater certainty requires a wider net.

**Stakeholder-friendly summary:** *"Based on a random sample of 25 states, we estimate the average state has around 10,800 certified organic livestock animals, and we're reasonably confident the true nationwide average falls somewhere between about 4,200 and 17,400. Our estimate would have been much less reliable with only 10 states — small samples of skewed data like this can swing widely."*
