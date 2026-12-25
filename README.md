<div align="center">

# Exploring ML

*A hands-on Machine Learning repository documenting data gathering, exploratory data analysis, and feature engineering.*

![Current Phase](https://img.shields.io/badge/Phase_3-Categorical_Encoding-065F46?style=for-the-badge)
![Progress](https://img.shields.io/badge/Progress-2%2F5_Phases-059669?style=for-the-badge)
![Notebooks](https://img.shields.io/badge/Notebooks-10-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Datasets](https://img.shields.io/badge/Unique_Datasets-12-3776AB?style=flat-square&logo=pandas&logoColor=white)

[Roadmap](#roadmap) · [Structure](#structure) · [Phase 1](#phase-1) · [Phase 2](#phase-2) · [Phase 3](#phase-3) · [Quick Reference](#quick-reference)

</div>

---

<a id="roadmap"></a>
## Roadmap

```mermaid
flowchart LR
    P1["✓ Phase 1<br/>Data Gathering"] --> P2["✓ Phase 2<br/>EDA & Cleaning"]
    P2 --> P3["● Phase 3<br/>Feature Engineering<br/>(Scaling ✓ · Encoding ●)"]
    P3 --> P4["Phase 4<br/>Model Building"]
    P4 --> P5["Phase 5<br/>Deployment"]

    style P1 fill:#065f46,stroke:#064e3b,color:#fff,stroke-width:1.5px
    style P2 fill:#065f46,stroke:#064e3b,color:#fff,stroke-width:1.5px
    style P3 fill:#059669,stroke:#047857,color:#fff,stroke-width:2px
    style P4 fill:#f5f0e6,stroke:#94a3b8,color:#334155
    style P5 fill:#f5f0e6,stroke:#94a3b8,color:#334155
```

| Phase | Status | Focus | Details |
| :--- | :---: | :--- | :---: |
| **Phase 1 · Data Gathering & Ingestion** | Completed | CSV/TSV, JSON, MySQL, REST APIs, Web Scraping | [View Page →](docs/phase-1.md) |
| **Phase 2 · EDA & Data Cleaning** | Completed | 7-question audit, univariate, bi-/multivariate, profiling | [View Page →](docs/phase-2.md) |
| **Phase 3 · Feature Engineering** | **In Progress** | Feature Scaling (completed), Categorical Encoding (current) | [View Page →](docs/phase-3.md) |
| **Phase 4 · Model Building & Evaluation** | Planned | Supervised & unsupervised models, cross-validation, tuning | — |
| **Phase 5 · Deployment** | Planned | Serialization, API serving, pipeline automation | — |

---

<a id="structure"></a>
## Repository Structure

```text
Machine Learning/
├── CSV/                            # CSV/TSV loading notebook and 6 tabular datasets
├── JSON & SQL/                     # JSON and MySQL query notebook with train.json
├── Fetching from API/              # Paginated REST API notebook and cric_ply.csv
├── WebScraping/                    # HTML scraping notebook and companies_info.csv
├── Understanding of Data/          # Initial 7-question data audit with books.csv
├── UniVariate Analysis/            # Single-feature distribution notebook with output.csv
├── Bi or MultiVariate Analysis/    # Multi-feature relationship plots notebook
├── Pandas Profiling/               # Automated EDA report notebook and tips_report.html
├── Feature Engineering/
│   ├── Standardization/            # standardization.ipynb and Social_Network_Ads.csv
│   └── Normalization/              # Conceptual reference documented in Phase 3
├── Standardization/                # Extended standardization notebook (std.ipynb) and dataset
├── docs/                           # Dedicated phase documentation pages
└── README.md                       # Repository overview
```

---

<a id="phase-1"></a>
## Phase 1: Data Gathering & Ingestion (Completed)

| Directory / Notebook | Dataset / Output | What It Does |
| :--- | :--- | :--- |
| [`CSV/working_with_csv.ipynb`](CSV/working_with_csv.ipynb) | 6 files (up to 19,158 rows) | Reads local and remote CSV/TSV files, handling delimiters, `latin-1` encoding, header offsets, chunking, date parsing, and converters. |
| [`JSON & SQL/working_with_json_and_sql.ipynb`](JSON%20%26%20SQL/working_with_json_and_sql.ipynb) | [`train.json`](JSON%20%26%20SQL/train.json) (39,774 rows) | Loads nested JSON files and live JSON endpoints, and queries a local MySQL database via `read_sql_query()`. |
| [`Fetching from API/API.ipynb`](Fetching%20from%20API/API.ipynb) | [`cric_ply.csv`](Fetching%20from%20API/cric_ply.csv) (1,525 × 3) | Fetches paginated records across 60 API offsets using `.env` credentials and merges them into one CSV. |
| [`WebScraping/webscrap.ipynb`](WebScraping/webscrap.ipynb) | [`companies_info.csv`](WebScraping/companies_info.csv) (40 × 8) | Scrapes company records across 10 pages with `BeautifulSoup`, custom headers, and fault-tolerant parsing. |

---

<a id="phase-2"></a>
## Phase 2: EDA & Data Cleaning (Completed)

### Initial Data Audit — 7 Diagnostic Questions

**Notebook:** [`Understanding of Data/dta.ipynb`](Understanding%20of%20Data/dta.ipynb) · **Dataset:** [`books.csv`](Understanding%20of%20Data/books.csv) (650 × 8)

| # | Question | Method | Purpose / Finding |
| :-: | :--- | :--- | :--- |
| **1** | How big is the data? | `df.shape` | Confirms row and column counts (`650 × 8`). |
| **2** | How does the data look? | `df.sample(5)` | Random sampling avoids ordering bias from `head()`. |
| **3** | What are the column data types? | `df.dtypes`, `df.info()` | Identifies numeric vs string columns (e.g., `Price` stored with `$`). |
| **4** | Are there missing values? | `df.isnull().sum()` | Checks null counts per column (`0` nulls in `books.csv`). |
| **5** | What is the statistical summary? | `df.describe()` | Mean rating `4.64`, IQR `4.5–4.8`, years `2009–2021`. |
| **6** | Are there duplicate rows? | `df.duplicated().sum()` | Verifies exact duplicates (`0` found). |
| **7** | Are numerical columns correlated? | `df.corr(numeric_only=True)` | Linear correlation (`User Rating` vs `Year`: `0.291`). |

### Notebooks

| Directory / Notebook | Dataset / Output | What It Does |
| :--- | :--- | :--- |
| [`Understanding of Data/dta.ipynb`](Understanding%20of%20Data/dta.ipynb) | [`books.csv`](Understanding%20of%20Data/books.csv) (650 × 8) | Performs the 7-question structural and statistical audit summarized above. |
| [`UniVariate Analysis/Uni_alys.ipynb`](UniVariate%20Analysis/Uni_alys.ipynb) | [`output.csv`](UniVariate%20Analysis/output.csv) (656 × 17) | Removes redundant index columns and plots single-feature categorical counts/shares and numerical distributions/outliers. |
| [`Bi or MultiVariate Analysis/bi_multi_variate.ipynb`](Bi%20or%20MultiVariate%20Analysis/bi_multi_variate.ipynb) | `tips`, `flights`, `iris` | Explores multi-variable relationships using scatter, pair, bar, box, line, heatmap, and clustermap plots. |
| [`Pandas Profiling/Pandas_prof.ipynb`](Pandas%20Profiling/Pandas_prof.ipynb) | [`tips_report.html`](Pandas%20Profiling/tips_report.html) | Generates an automated standalone HTML profiling report using `ydata_profiling`. |

---

<a id="phase-3"></a>
## Phase 3: Feature Engineering (In Progress)

> **Data Leakage Rule:** Always split first (`train_test_split`), fit transformers on `X_train` only, then apply `transform()` to both `X_train` and `X_test`.

### 1. Feature Scaling — Numerical Data (Completed)

| Family | Method | Class | Formula | Range / Property | Use Case |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Standardization** | Z-Score Scaling | `StandardScaler` | $x' = \frac{x - \mu}{\sigma}$ | Mean `0`, Std `1` | Gaussian-like data, LogReg, SVM, KNN, PCA |
| **Normalization** | Min-Max Scaling | `MinMaxScaler` | $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$ | Bounded `[0, 1]` | Known bounds, images, Neural Nets |
| **Normalization** | Mean Normalization | *Manual* | $x' = \frac{x - \mu}{x_{\max} - x_{\min}}$ | Centered `[-1, 1]` | Centered bounded features |
| **Normalization** | Max Absolute Scaling | `MaxAbsScaler` | $x' = \frac{x}{\lvert x_{\max} \rvert}$ | `[-1, 1]`, keeps `0` | Sparse matrices (TF-IDF, BoW) |
| **Normalization** | Robust Scaling | `RobustScaler` | $x' = \frac{x - \text{median}}{\text{IQR}}$ | Median `0`, IQR `1` | Datasets with strong outliers |

| Directory / Notebook | Dataset | What It Does |
| :--- | :--- | :--- |
| [`Feature Engineering/Standardization/standardization.ipynb`](Feature%20Engineering/Standardization/standardization.ipynb) | [`Social_Network_Ads.csv`](Feature%20Engineering/Standardization/Social_Network_Ads.csv) (400 rows) | Applies `StandardScaler` after a 90/10 split and compares before vs. after scatter and KDE plots. |
| [`Standardization/std.ipynb`](Standardization/std.ipynb) | [`Social_Network_Ads.csv`](Standardization/Social_Network_Ads.csv) (400 rows) | Extended analysis showing `LogisticRegression` gain (`0.658 → 0.867`), unchanged `DecisionTreeClassifier` (`0.875`), and outlier effects. |
| `Feature Engineering/Normalization/` | — | No implementation file; all four normalization methods are documented above. |

### 2. Categorical Encoding — Categorical Data (In Progress)

| Data Type | Encoder | Example | Note |
| :--- | :--- | :--- | :--- |
| **Ordinal** (ordered) | `OrdinalEncoder` | `Low < Medium < High → 0, 1, 2` | Explicitly specify `categories` order. |
| **Nominal** (unordered) | `OneHotEncoder` | `City → binary columns` | Use `drop='first'` for linear models to avoid multicollinearity. |
| **Target (`y`)** | `LabelEncoder` | `No / Yes → 0, 1` | Use only for the target column `y`. |

### 3. Planned Topics

- **High-Cardinality Encoding:** Target/Mean, Frequency, Binary, and rare-category grouping
- **Missing Value Imputation:** `SimpleImputer`, `KNNImputer`, `IterativeImputer`
- **Outlier Handling:** Z-score, IQR capping/trimming, Winsorization
- **Distribution Transforms:** Log, Reciprocal, Square Root, Box-Cox, Yeo-Johnson, Binning
- **Pipelines:** `ColumnTransformer` and `Pipeline`

---

<a id="quick-reference"></a>
## Quick Reference

<details>
<summary><b>Decision Guide (EDA · Scaling · Encoding · Leakage)</b></summary>

| Topic | Situation | Choice | Note |
| :--- | :--- | :--- | :--- |
| **EDA** | 1 Categorical feature | `countplot` / `pie(autopct)` | Counts vs percentage share |
| **EDA** | 1 Numerical feature | `displot(kde=True)` / `boxplot` | Distribution, median, IQR, outliers |
| **EDA** | Num × Num | `scatterplot` / `pairplot` | Use `hue` & `style` for extra dimensions |
| **EDA** | Cat × Cat / Matrix | `crosstab` → `heatmap` / `clustermap` | Contingency frequencies & clustering |
| **Scaling** | Gaussian-like data | `StandardScaler` | Mean `0`, Std `1` (LogReg, SVM, KNN, PCA) |
| **Scaling** | Bounded `[0, 1]` range | `MinMaxScaler` | Sensitive to outliers |
| **Scaling** | Strong outliers present | `RobustScaler` | Uses median and IQR |
| **Scaling** | Sparse matrix | `MaxAbsScaler` | Scales to `[-1, 1]`, preserves zeros |
| **Scaling** | Tree models (DT, RF, XGBoost) | Not required | Split-based models are scale-invariant |
| **Encoding** | Ordinal data (ordered) | `OrdinalEncoder` | Pass explicit `categories` order |
| **Encoding** | Nominal data (unordered) | `OneHotEncoder` | `drop='first'` for linear models |
| **Encoding** | Target variable (`y`) | `LabelEncoder` | Use for `y` only |
| **Leakage** | Fitting transforms | `split → fit(X_train) → transform` | Never fit before splitting |

</details>
