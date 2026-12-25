# Phase 2: EDA & Data Cleaning

**Status:** Completed · **Notebooks:** 4 · **Artifacts:** 3

[Home](../README.md) · [Phase 1](phase-1.md) · **Phase 2** · [Phase 3](phase-3.md) · [Quick Reference](cheat-sheet.md)

---

## Initial Data Audit — 7 Diagnostic Questions

**Notebook:** [`Understanding of Data/dta.ipynb`](../Understanding%20of%20Data/dta.ipynb) · **Dataset:** [`books.csv`](../Understanding%20of%20Data/books.csv) (650 × 8)

| # | Question | Method | Purpose / Finding |
| :-: | :--- | :--- | :--- |
| 1 | How big is the data? | `df.shape` | Confirms row and column counts (`650 × 8`). |
| 2 | How does the data look? | `df.sample(5)` | Random sampling avoids ordering bias from `head()`. |
| 3 | What are the column data types? | `df.dtypes`, `df.info()` | Identifies numeric vs string columns (e.g., `Price` stored with `$`). |
| 4 | Are there missing values? | `df.isnull().sum()` | Checks null counts per column (`0` nulls in `books.csv`). |
| 5 | What is the statistical summary? | `df.describe()` | Mean rating `4.64`, IQR `4.5–4.8`, years `2009–2021`. |
| 6 | Are there duplicate rows? | `df.duplicated().sum()` | Verifies exact duplicates (`0` found). |
| 7 | Are numerical columns correlated? | `df.corr(numeric_only=True)` | Linear correlation (`User Rating` vs `Year`: `0.291`). |

---

## Notebooks

| Directory / Notebook | Dataset / Output | What It Does |
| :--- | :--- | :--- |
| [`Understanding of Data/dta.ipynb`](../Understanding%20of%20Data/dta.ipynb) | [`books.csv`](../Understanding%20of%20Data/books.csv) (650 × 8) | Performs the 7-question structural and statistical audit above. |
| [`UniVariate Analysis/Uni_alys.ipynb`](../UniVariate%20Analysis/Uni_alys.ipynb) | [`output.csv`](../UniVariate%20Analysis/output.csv) (656 × 17) | Removes redundant index columns and plots single-feature categorical counts/shares and numerical distributions/outliers. |
| [`Bi or MultiVariate Analysis/bi_multi_variate.ipynb`](../Bi%20or%20MultiVariate%20Analysis/bi_multi_variate.ipynb) | `tips`, `flights`, `iris` | Explores multi-variable relationships using scatter, pair, bar, box, line, heatmap, and clustermap plots. |
| [`Pandas Profiling/Pandas_prof.ipynb`](../Pandas%20Profiling/Pandas_prof.ipynb) | [`tips_report.html`](../Pandas%20Profiling/tips_report.html) | Generates an automated standalone HTML profiling report using `ydata_profiling`. |

---

## Skills Checklist (5/5)

- [x] Running the 7-question structural dataset audit (`shape`, `sample`, `info`, `isnull`, `describe`, `duplicated`, `corr`)
- [x] Removing index-export artifacts (`Unnamed: 0`) and inspecting column bounds
- [x] Visualizing univariate categorical (`countplot`, `pie`) and numerical (`histplot`, `displot` + KDE, `boxplot`) distributions
- [x] Analyzing bi-/multivariate relationships (`scatterplot`, `barplot`, `lineplot`, `pairplot`, `crosstab` + `heatmap`/`clustermap`)
- [x] Generating automated interactive HTML EDA reports via `ydata_profiling`
