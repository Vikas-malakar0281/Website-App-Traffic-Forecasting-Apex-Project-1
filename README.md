# Forecasting Next-Day Visits to the U.S. Department of Energy Website

**Advanced Apex Project 1 (N4: Website/App Traffic Forecasting)**
M.Sc. Data Science and AI (Digital), BITS Pilani, Cohort 3

A next-day traffic forecasting project built on real Digital Analytics Program data from the U.S. Department of Energy website (2018). A simple three-input regression is compared honestly against two no-model benchmarks, with a focus on clean data handling, leakage-free features, and a time-ordered evaluation.

---

## Table of Contents

- [About the Apex Project](#about-the-apex-project)
- [Project Outline](#project-outline)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Results](#results)
- [Where the Model Fails](#where-the-model-fails)
- [Limitations and Future Work](#limitations-and-future-work)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)
- [Tech Stack](#tech-stack)
- [References](#references)
- [Author](#author)

---

## About the Apex Project

The **Advanced Apex Project 1** is a **graded assignment** in the M.Sc. Data Science and AI programme at BITS Pilani (Digital), Cohort 3. Students choose one problem statement from a set of options and carry it through the full data science workflow on a real-world dataset that they source themselves.

This project is my submission for problem statement **N4: Website/App Traffic Forecasting**, a regression-based time-series task that uses features such as lags, moving averages, exponential smoothing, trend and seasonality.

**Why it exists:** the assignment is designed to test the end-to-end skills taught in the course rather than any single technique:

- sourcing a genuine dataset that needs real preprocessing, not a pre-cleaned file
- framing a business problem and defining the decision it supports
- checking data quality and documenting every decision
- engineering features without data leakage
- validating with a chronological split and comparing against simple baselines
- reporting results and limitations honestly

**Deliverables:** a consolidated Jupyter notebook (all code, outputs and written decisions) and a final report.

## Project Outline

| Stage | What was done |
|---|---|
| 1. Problem framing | Define the decision: a website analytics team planning one day ahead (server capacity, support cover, content releases) needs a sensible guess of tomorrow's traffic |
| 2. Data sourcing | Department of Energy "Top traffic sources" extract, 1 Jan to 31 Dec 2018 |
| 3. Data quality | Check missing cells, duplicates, constant columns, outliers and absent dates |
| 4. EDA | Weekly pattern, unusual days, monthly level shifts, autocorrelation |
| 5. Feature engineering | `lag_1`, `lag_7`, `is_weekend`, with leakage rules |
| 6. Baseline | Linear regression, plus two no-model rules |
| 7. Experiments | Rolling averages, exponential smoothing and training-row cleaning, tested on validation folds |
| 8. Final evaluation | MAE, RMSE and MAPE on a later, unseen test period, with error analysis |
| 9. Conclusion | What the evidence supports and what it does not |

## Dataset

- **Source:** U.S. Department of Energy "Top traffic sources" extract from the GSA Digital Analytics Program (analytics.usa.gov)
- **Period:** 1 January to 31 December 2018
- **Size:** 26,598 rows, where one row is one traffic source on one day
- **Target:** total listed visits per day, obtained by summing the visits of all sources for each date
- **Coverage:** 361 of 365 days are present. 24 and 25 April and 29 and 30 November are missing from the source and are deliberately left empty

| Column | Meaning |
|---|---|
| `report_name` | Constant ("Top traffic sources"); not used in the model |
| `report_agency` | Constant ("Department of Energy"); not used in the model |
| `date` | Calendar date; index of the daily series |
| `source` | Traffic-source label (e.g. `google`, `(direct)`) |
| `visits` | Visits from that source on that date; summed per day to form the target |
| `has_social_referral` | Social-referral flag; descriptive only |

**Things to know:**

- The smallest source-day is 101 visits, so small sources are hidden. The target is *listed visits*, not total traffic.
- An earlier working file was found to be missing records. All twelve monthly files were downloaded again and the dataset was rebuilt, so every result here comes from the rebuilt data and replaces earlier results.
- The original download URL and date were not recorded.

## Methodology

**Data quality decisions**

- No missing cells or duplicates were found.
- The two constant columns were excluded.
- About 3,257 source-day outliers were kept, because they are the natural tail of traffic (a few large sources, many small ones) and capping them would distort the daily total.
- The four absent days were left empty rather than filled with zero or an estimate, which keeps the test period free of invented numbers.

**Features (all known before the day starts)**

- `lag_1`: yesterday's visits
- `lag_7`: visits on the same weekday last week
- `is_weekend`: weekend flag

Same-day source counts and the social flag are excluded because they are only known after the day ends. A row is used only when its target day and both lag days were observed, which gives 348 usable rows out of 365 days.

**Split and evaluation**

- Chronological 80/20 split with no shuffling: 278 training days (8 Jan to 17 Oct) and 70 test days (18 Oct to 31 Dec)
- The test period was untouched until the final evaluation
- Seed 42 is set for reproducibility

**Benchmarks**

- Same as yesterday (no model)
- Same weekday last week (no model)
- Baseline linear regression on the three inputs

**Experiments** (six expanding-window validation folds, training period only)

A change was accepted only if it cut validation error by at least 3% and won at least 5 of 6 folds.

| Experiment | Outcome |
|---|---|
| Rolling averages and exponential smoothing (6 variants) | No consistent gain, rejected |
| Dropping 7 training rows built around abnormal days (1 to 2 Jan, 23 to 24 May) | Validation MAE fell 14.7%, 5 of 6 folds improved, adopted |
| Combining both | Under 2% extra gain, not adopted |

The final model is the same three-input linear regression, trained on 271 days.

## Key Findings

- **The week drives everything.** Weekends average 40,699 visits against 83,422 on weekdays, 51% lower. The same weekday last week correlates 0.79 with today; yesterday only 0.53.
- **Some days are unexplained.** 1 to 2 January and 23 to 24 May (mid-week, no known holiday) are far below normal.
- **The level moves over the year.** Monthly averages run from about 61,400 in December to 81,739 in October. With one year of data, seasonal effects cannot be separated from one-off events.
- **Data cleaning beat model complexity.** The biggest gain came from removing distorted training rows, not from a fancier model.

## Results

Test period: 70 days (18 Oct to 31 Dec). The average day in this period had about 71,970 visits.

| Model | MAE | RMSE | MAPE |
|---|---|---|---|
| Same as yesterday (no model) | 19,509 | 24,041 | 35.3% |
| Same weekday last week (no model) | 13,038 | 20,346 | 23.8% |
| Baseline regression | 13,716 | 17,819 | 25.5% |
| **Final regression** | **12,387** | 18,081 | **23.0%** |

A typical forecast from the final model is off by about 12,400 visits, roughly 17% of an average day. It is 9.7% better than the baseline regression and 5.0% better than the same-weekday rule. This is not a clear win over the rule, which was slightly better on the validation days and in the quiet weeks of the test period.

## Where the Model Fails

| Test sub-period | Days | Final model MAE | Same-weekday MAE |
|---|---|---|---|
| 18 Oct to 20 Nov | 34 | 5,960 | 5,792 |
| 21 Nov to 31 Dec | 36 | 18,458 | 19,881 |

- In ordinary weeks the model is off by about 8% on average. From Thanksgiving week onward it is off by about 37%, and that stretch produces 76.6% of all the error.
- The largest misses are 24 and 25 December and 21 to 22 November, when traffic collapsed but the model, knowing only last week, predicted a normal weekday (over-forecasts of 38,000 to 55,000 visits).
- The reverse also happens: 13 December was very busy (103,163) and was forecast at 49,053.

## Limitations and Future Work

**Limitations**

- Only one year of data, so seasonality cannot be separated from one-off events
- A single test period dominated by the holiday season
- Four absent days
- The target covers only listed sources
- No information about campaigns or site changes
- The original data URL and retrieval date were not recorded

**Next steps**

- Add a holiday calendar feature (federal holidays and surrounding days)
- Evaluate on several rolling holdouts instead of one
- Split the series into large and small sources

## Repository Structure

```
.
├── Apex1_Final_Consolidated_Notebook.ipynb   # Full analysis: code, outputs, written decisions (Sections A to J)
├── Apex1_Final_Report.docx                   # Final report
├── source/
│   └── traffic-source-3-2018.csv             # Merged DoE "Top traffic sources" data, 2018
├── requirements.txt                          # Python dependencies
└── README.md
```

**Notebook sections**

| Section | Contents |
|---|---|
| A | Business problem, objective, expected outcome |
| B | Data source, structure, data dictionary |
| C | Data quality and preprocessing |
| D | Exploratory data analysis |
| E | Feature engineering and target |
| F | Baseline model |
| G | Controlled experiments and route to the final setting |
| H | Evaluation on the unseen later period, error analysis |
| I | Interpretation, insights, limitations, conclusion |
| J | Reproducibility, final evidence summary, references |

## How to Run

Requires Python 3.9 or later.

```bash
# 1. Clone the repository
git clone https://github.com/Vikas-malakar0281/<repo-name>.git
cd <repo-name>

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook Apex1_Final_Consolidated_Notebook.ipynb
```

In Jupyter, choose **Kernel → Restart & Run All**. The notebook uses relative paths only and finds `traffic-source-3-2018.csv` either beside the notebook or in the `source/` folder. The Python and library versions used are printed in Section J.

**Suggested `requirements.txt`**

```
pandas
numpy
matplotlib
scikit-learn
jupyter
```

## Tech Stack

- Python 3.9+
- pandas, NumPy
- scikit-learn (`LinearRegression`)
- Matplotlib
- Jupyter Notebook

## References

- 18F. (2016). *Analytics.usa.gov: Agency-specific dashboards*. U.S. General Services Administration.
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice* (3rd ed.). OTexts. https://otexts.com/fpp3/
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825-2830.
- U.S. General Services Administration. *Digital Analytics Program (DAP) API*. https://open.gsa.gov/api/dap/

## Author

**Vikas Malakar**
M.Sc. Data Science and AI, BITS Pilani (Digital), Cohort 3
GitHub: [Vikas-malakar0281](https://github.com/Vikas-malakar0281)
