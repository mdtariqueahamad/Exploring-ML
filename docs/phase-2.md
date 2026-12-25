<div align="center">

# Phase 2 · EDA & Data Cleaning

![Status](https://img.shields.io/badge/Status-Completed-00C853?style=flat-square)
![Notebooks](https://img.shields.io/badge/Notebooks-4-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Artifacts](https://img.shields.io/badge/Artifacts-3-3776AB?style=flat-square&logo=pandas&logoColor=white)

[← Home](../README.md) · [← Phase 1](phase-1.md) · **Phase 2** · [Phase 3: Feature Eng. →](phase-3.md) · [Cheat Sheet](cheat-sheet.md)

</div>

---

Systematically auditing raw datasets, pruning structural artifacts, uncovering distributions and outliers, mapping multi-variable relationships, and automating statistical profiling before feature transformation.

## 1. Initial 7-Step Data Audit

**Notebook:** [`Understanding of Data/dta.ipynb`](../Understanding%20of%20Data/dta.ipynb) · **Dataset:** [`books.csv`](../Understanding%20of%20Data/books.csv) (650 × 8)

| # | Diagnostic Question | Method Used | Insight Surfaced on `books.csv` |
| :-: | :--- | :--- | :--- |
| **1** | How big is the data? | `df.shape` | Confirmed 650 rows and 8 attributes |
| **2** | How does the data look? | `df.sample(5)` | Random sampling avoids `head()` ordering bias |
| **3** | What are the column data types? | `df.dtypes`, `df.info()` | Identified numeric (`float64`, `int64`) vs string fields (`Price` stored with `$`) |
| **4** | Are there missing values? | `df.isnull().sum()` | Verified zero nulls across all 8 columns |
| **5** | What is the statistical summary? | `df.describe()` | Mean rating `4.64`, IQR `4.5–4.8`, years spanning `2009–2021` |
| **6** | Are there duplicate rows? | `df.duplicated().sum()` | Confirmed 0 exact duplicate records |
| **7** | Are numerical columns correlated? | `df.corr(numeric_only=True)` | Measured linear correlation (`User Rating` vs `Year`: `0.291`) |

---

## 2. Univariate Analysis

**Notebook:** [`UniVariate Analysis/Uni_alys.ipynb`](../UniVariate%20Analysis/Uni_alys.ipynb) · **Dataset:** [`output.csv`](../UniVariate%20Analysis/output.csv) (656 × 17 cricket stats)

Drops redundant exported index columns (`Unnamed: 0`, `Unnamed: 0.1`) to isolate 14 meaningful attributes, then analyzes categorical and numerical distributions independently.

| Feature Type | Visualizations & Checks | Purpose |
| :--- | :--- | :--- |
| **Categorical** (`output`) | `sns.countplot()`, `value_counts().plot(kind="pie")`, `plt.pie(..., autopct="%1.1f%%")` | Compares class counts and exact percentage shares across categories |
| **Numerical** (`Ave`, `SR`, `Mat`, `Runs`) | `sns.histplot()`, `sns.displot(..., kde=True)`, `sns.boxplot()`, `.min()` / `.max()` | Inspects skewness, density curves (KDE), IQR spread, bounds (`SR`: `0.0–183.33`), and extreme outliers |

---

## 3. Bi- & Multivariate Analysis

**Notebook:** [`Bi or MultiVariate Analysis/bi_multi_variate.ipynb`](../Bi%20or%20MultiVariate%20Analysis/bi_multi_variate.ipynb) · **Datasets:** Seaborn `tips`, `flights`, `iris`

| Variable Pairing | Technique | What It Reveals |
| :--- | :--- | :--- |
| **Numerical × Numerical** | `sns.scatterplot(..., hue, style)`, `sns.pairplot(..., hue)` | Linear/cluster trends (`total_bill` vs `tip`) and all-pairs feature separability (`iris` species) |
| **Numerical × Categorical** | `sns.barplot()`, `sns.boxplot()`, `sns.lineplot()` | Category means with confidence intervals (`day` vs `total_bill`/`tip`), class spread, and time trends (`year` vs `passengers`) |
| **Categorical × Categorical** | `pd.crosstab()` + `sns.heatmap()`, `sns.clustermap()` | Contingency frequencies (`sex`/`size` vs `smoker`) and hierarchical similarity clustering |
| **Pivoted Matrix** | `flights.pivot_table()` + `sns.heatmap()` | Monthly seasonal passenger intensity across years |

---

## 4. Automated Profiling

**Notebook:** [`Pandas Profiling/Pandas_prof.ipynb`](../Pandas%20Profiling/Pandas_prof.ipynb) · **Artifact:** [`tips_report.html`](../Pandas%20Profiling/tips_report.html)

Uses `ydata_profiling.ProfileReport` on the `tips` dataset to generate a standalone interactive HTML audit summarizing variable types, distributions, correlations, interactions, and data quality alerts in one command.

---

## Skills Checklist (5/5)

- [x] Running the 7-step structural dataset audit (`shape`, `sample`, `info`, `isnull`, `describe`, `duplicated`, `corr`)
- [x] Removing index-export artifacts (`Unnamed: 0`) and inspecting column bounds
- [x] Visualizing univariate categorical (`countplot`, `pie`) and numerical (`histplot`, `displot` + KDE, `boxplot`) distributions
- [x] Analyzing bi-/multivariate relationships (`scatterplot`, `barplot`, `lineplot`, `pairplot`, `crosstab` + `heatmap`/`clustermap`)
- [x] Generating automated interactive HTML EDA reports via `ydata_profiling`

---

<div align="center">

[← Phase 1: Ingestion](phase-1.md) · [Home](../README.md) · [Next: Phase 3 — Feature Engineering →](phase-3.md)

</div>
