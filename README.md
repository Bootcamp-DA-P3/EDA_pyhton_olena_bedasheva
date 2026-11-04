# US COVID-19 Historical Time-Series: EDA & Statistical Analysis

## Project Overview

This repository contains an Exploratory Data Analysis (EDA) and rigorous statistical testing pipeline for historical COVID-19 tracking data in the United States. The project focuses on handling severe structural missingness in state-level epidemiological reporting, engineering time-series features to neutralize administrative artifacts, and mathematically evaluating the progression of viral waves across different jurisdictions.

## Dataset

The analysis uses the `all-states-history.csv` dataset provided by the **COVID Tracking Project**. It spans from January 2020 to March 2021 and contains 41 daily tracking metrics across 56 US jurisdictions.

## Methodology & Workflow

### 1. Automated Initial Profiling

To visualised the full output I recommend open it in Google Collab: https://colab.research.google.com/drive/1n1Gg3Gd-LJeaI6IYO8M-Oi5WNrSL_qlH?usp=sharing . Because the file size exceeds the maximum of 100 Mb of Githb, the notebook on Github doesn´t include the full ouput.
The project began with a macro-level assessment using the **`ydata-profiling`** package (whcih is now called fg-data-profiling). This provided an automated, comprehensive HTML report detailing variable distributions, high-missingness alerts (e.g., specific antigen testing metrics), and initial correlation warnings, which guided the subsequent manual data pruning strategy.

### 2. Data Cleaning & Imputation Strategy

Due to the disparate adoption of tracking infrastructure across states, the dataset suffered from Missing Not At Random (MNAR) gaps (e.g., 40.4% missingness in hospitalization metrics). Global imputation methods (like dataset-wide means) were rejected to prevent data leakage between states. Instead, a strict state-by-state custom pipeline was implemented:

* **Temporal Filtering:** Removed January and February 2020 due to extreme sparsity prior to the establishment of national testing infrastructure.

* **Left-Censored Baseline Adjustment:** Backfilled pre-outbreak missing values with zeros up to the first valid report.

* **Monotonic Interpolation & LOCF:** Internal gaps were resolved via time-based linear interpolation, and right-censored gaps were handled using Last Observation Carried Forward (LOCF) to maintain the non-decreasing nature of cumulative counts.

### 3. Time-Series Engineering & Visual Analysis

* **Smoothing Administrative Seasonality:** Applied 7-day rolling averages across daily delta variables to neutralize reporting artifacts (e.g., routine weekend reporting lags and artificial Tuesday data dumps).

* **Population Normalization:** Adjusted raw case volumes to the epidemiological standard of "cases per 100,000 residents" using 2020 US Census baseline data to allow for accurate cross-state severity comparisons.

* **Visualizing Clinical Lags:** Engineered dual-axis visualizations to map the 14-to-21-day delay between initial case surges and subsequent mortality peaks.

### 4. Non-Parametric Statistical Testing

Because epidemiological time-series data reflects non-linear viral growth, assumptions of normality were explicitly tested prior to running predictive comparisons:

* **Normality Assumption:** D'Agostino's K-squared Test ($p < 0.05$) confirmed the data was heavily right-skewed and non-normal.

* **Distribution Comparison:** The Mann-Whitney U Test was utilized to prove statistically significant differences in testing distributions between contrasting states (e.g., CA vs. NY).

* **Variable Relationships:** Spearman Rank Correlation was applied (alongside `.shift()` time-lags) to measure the monotonic relationships between smoothed Daily Cases and lagging clinical outcomes like Hospitalizations and Deaths.

## Tech Stack

* **Python 3**

* **Pandas & NumPy:** Data manipulation, time-series shifts, rolling windows, and grouped imputation.

* **ydata-profiling:** Automated preliminary exploratory data analysis.

* **Matplotlib & Seaborn:** Dual-axis time-series plotting, boxplots, and correlation heatmaps.

* **SciPy & Statsmodels:** Non-parametric hypothesis testing (Mann-Whitney U, Spearman Rank) and Q-Q plots.

## Usage

To run the analysis:

1. Clone this repository.

2. Ensure you have the required packages installed: `pip install pandas numpy matplotlib seaborn scipy statsmodels `fg-data-profiling

3. Download the `all-states-history.csv` file from the COVID Tracking Project and place it in the root directory.

4. Execute the Jupyter/Colab notebook sequentially.
