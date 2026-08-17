\# A/B Test Analysis — Checkout Page Conversion



\## Overview

This project analyzes an A/B test run on an e-commerce grocery website to determine whether a redesigned checkout page increased conversion rate compared to the existing page. The analysis uses real hypothesis testing techniques — not just a visual comparison — to reach a statistically grounded, business-ready recommendation.



\## Business Question

Does the new checkout page design lead to a statistically significant increase in conversion rate compared to the existing design?



\## Dataset

\- \*\*Source:\*\* \[Grocery website data for AB test](https://www.kaggle.com/datasets) (Kaggle)

\- \*\*Size:\*\* 184,588 rows, 5 columns, no missing values or duplicates

\- \*\*Key columns:\*\*

&#x20; - `ServerID` — used to define experiment group (1 = control, 2 \& 3 = treatment)

&#x20; - `VisitPageFlag` — conversion outcome (1 = converted, 0 = did not)

&#x20; - `LoggedInFlag` — whether the user was logged in



\## Methodology

1\. Data loading and validation (nulls, duplicates, data types)

2\. Group construction (control vs. treatment) from `ServerID`

3\. Exploratory analysis — conversion rate and counts per group

4\. Hypothesis testing — two-proportion z-test (`statsmodels`)

5\. 95% confidence interval on the difference in conversion rates

6\. Visualization of results

7\. Business recommendation based on statistical findings



\## Key Results

| Metric | Control (old page) | Treatment (new page) |

|---|---|---|

| Sample size | 61,591 | 122,997 |

| Conversions | 4,166 | 6,574 |

| Conversion rate | 6.76% | 5.34% |



\- \*\*Z-statistic:\*\* 12.28

\- \*\*P-value:\*\* < 0.001

\- \*\*95% Confidence Interval (difference):\*\* \[1.19%, 1.66%]



\## Finding

The redesigned checkout page \*\*significantly underperformed\*\* the existing page — a statistically significant drop of 1.42 percentage points in conversion rate (p < 0.001).



\## Recommendation

Do not launch the new page design. Retain the existing page and investigate the cause of the drop (e.g., segment by user type, review page load time/layout, gather user feedback) before considering a re-test.



\## Tools \& Libraries

\- Python — pandas, numpy

\- statsmodels (`proportions\_ztest`, `confint\_proportions\_2indep`)

\- matplotlib, seaborn

\- Jupyter Notebook



\## Files

\- `ab\_test\_analysis.ipynb` — full analysis notebook

\- `grocerywebsiteabtestdata.csv` — dataset used

