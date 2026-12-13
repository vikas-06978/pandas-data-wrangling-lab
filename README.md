# Pandas Data Wrangling & Global Socioeconomic EDA

An applied Exploratory Data Analysis (EDA) project analyzing **194 countries across 64 socioeconomic, demographic, and governance indicators**, paired with **7 modular reference notebooks** implementing core `pandas` and `numpy` data manipulation workflows.

---

## Repository Structure

* **`project/`**: End-to-end exploratory analysis on `Countries.csv` (194 rows x 64 columns), answering targeted demographic, political, and regional queries using boolean indexing, `.nlargest()`, missing-value diagnostics, and `.apply()` transformations.
* **`notebooks/`**: Seven structured notebooks covering `Series`, `DataFrame` slicing (`.loc`/`.iloc`), missing-data imputation, relational joins (`merge`, `join`, `concat`), `groupby().agg()`, and `pivot_table` / `crosstab` reshaping.

---

## Featured Project: Global Countries Socioeconomic EDA (`project/`)

* **Dataset:** `Countries.csv` containing **194 countries** and **64 features** spanning population, GDP, land and energy metrics, press freedom, and democracy scores.
* **Techniques Used:** Multi-condition boolean filtering, `sort_values()`, `.nlargest()`, `.isna().count()` null audits, subset aggregation, and custom string parsing with `.apply()`.
* **Key Findings Extracted:**
  * **Population Extremes:** Identified **India** (capital: *New Delhi*) as the most populous country and **Tuvalu** (capital: *Funafuti*) as the least populous; **Nigeria** leads population within Africa.
  * **Governance & Democracy Rankings:** Ranked top 5 nations by `democracy_score` (**Norway** at 9.87, followed by **Iceland**, **Sweden**, **New Zealand**, and **Denmark**) and found **7 countries** with unrecorded political leaders.
  * **Regional & Naming Insights:** Identified **22 distinct global regions** (including **10 countries** in Eastern Europe) and found **125 countries** containing `"Republic"` in their official full name.

---

## Core Pandas Modules Covered (`notebooks/`)

| Notebook | Core Operations & Analytical Patterns |
| :--- | :--- |
| **`01_pandas_series.ipynb`** | Creating 1D labeled `Series` from Python lists, NumPy arrays, and dictionaries with custom indexes |
| **`02_dataframe_selection_filtering.ipynb`** | Constructing `DataFrames`, column creation/dropping, `.loc[]` vs. `.iloc[]` slicing, and compound `&` boolean masks |
| **`03_missing_data_handling.ipynb`** | Detecting nulls (`isna().sum()`, `isna().any()`), threshold row dropping (`dropna(thresh=...)`), and constant/dictionary/mean imputation (`fillna()`) |
| **`04_merging_joining_concat.ipynb`** | Relational joins via `pd.merge()` (`inner`, `left`, `right`, `outer`), index-based `.join()`, and row/column stacking via `pd.concat()` |
| **`05_groupby_aggregations.ipynb`** | Single- and multi-column `groupby()` operations and summary statistics (`sum`, `mean`, `median`, `std`, `min`, `max`) via `.agg()` |
| **`06_pivot_tables_crosstabs.ipynb`** | Datetime feature extraction (`.dt.month_name()`, `.dt.quarter`), multi-value `pd.pivot_table()`, and frequency matrices via `pd.crosstab()` |
| **`07_dataframe_ops_apply.ipynb`** | Schema inspection (`.shape`, `.info()`, `.describe()`), vectorized arithmetic, and row/column transformations via `.apply(lambda ...)` |

---

## Quick Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/vikas-06978/pandas-data-wrangling-lab.git](https://github.com/vikas-06978/pandas-data-wrangling-lab.git)
   cd pandas-data-wrangling-lab
