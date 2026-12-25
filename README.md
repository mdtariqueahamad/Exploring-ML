# Exploring ML

A hands-on Machine Learning repository documenting data gathering, exploratory data analysis, and feature engineering.

![Current Phase](https://img.shields.io/badge/Phase_3-Categorical_Encoding-065F46?style=flat-square)
![Progress](https://img.shields.io/badge/Progress-2%2F5_Phases_Completed-059669?style=flat-square)
![Notebooks](https://img.shields.io/badge/Notebooks-10-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Datasets](https://img.shields.io/badge/Unique_Datasets-12-3776AB?style=flat-square&logo=pandas&logoColor=white)

[Roadmap](#roadmap) · [Structure](#repository-structure) · [Phase 1](#phase-1-data-gathering--ingestion-completed) · [Phase 2](#phase-2-eda--data-cleaning-completed) · [Phase 3](#phase-3-feature-engineering-in-progress) · [Quick Reference](#quick-reference) · [Skills Tracker](#skills-tracker)

---

## Roadmap

```mermaid
flowchart LR
    P1["Phase 1<br/>Data Gathering (Done)"] --> P2["Phase 2<br/>EDA & Cleaning (Done)"]
    P2 --> P3["Phase 3<br/>Feature Engineering (Current)"]
    P3 --> P4["Phase 4<br/>Model Building"]
    P4 --> P5["Phase 5<br/>Deployment"]

    style P1 fill:#065f46,stroke:#064e3b,color:#fff
    style P2 fill:#065f46,stroke:#064e3b,color:#fff
    style P3 fill:#059669,stroke:#047857,color:#fff
    style P4 fill:#f5f0e6,stroke:#94a3b8,color:#334155
    style P5 fill:#f5f0e6,stroke:#94a3b8,color:#334155
```

| Phase | Status | Core Focus | Artifacts |
| :---: | :---: | :--- | :---: |
| **1** | Completed | Data Gathering & Ingestion — CSV/TSV, JSON, MySQL, REST APIs, Web Scraping | 4 Notebooks · 9 Data Files |
| **2** | Completed | EDA & Data Cleaning — 7-question audit, univariate, bi-/multivariate, profiling | 4 Notebooks · 3 Artifacts |
| **3** | **In Progress** | Feature Engineering — Scaling (completed), Categorical Encoding (current) | 2 Notebooks · 1 Dataset |
| **4** | Planned | Model Building & Evaluation — supervised/unsupervised models, cross-validation, tuning | — |
| **5** | Planned | Deployment — serialization, API serving, pipeline automation | — |

---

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
└── README.md                       # Complete repository documentation
```

---

## Phase 1: Data Gathering & Ingestion (Completed)

### Notebooks

| Directory / Notebook | Dataset / Output | What It Does |
| :--- | :--- | :--- |
| [`CSV/working_with_csv.ipynb`](CSV/working_with_csv.ipynb) | 6 datasets (up to 19,158 rows) | Reads local and remote CSV/TSV files, handling custom delimiters, `latin-1` encoding, header offsets, chunking, date parsing, and converters. |
| [`JSON & SQL/working_with_json_and_sql.ipynb`](JSON%20%26%20SQL/working_with_json_and_sql.ipynb) | [`train.json`](JSON%20%26%20SQL/train.json) (39,774 rows) | Loads nested JSON files and live JSON endpoints, and queries a local MySQL database via `read_sql_query()`. |
| [`Fetching from API/API.ipynb`](Fetching%20from%20API/API.ipynb) | [`cric_ply.csv`](Fetching%20from%20API/cric_ply.csv) (1,525 × 3) | Fetches paginated records across 60 API offsets using `.env` credentials and merges them into one CSV. |
| [`WebScraping/webscrap.ipynb`](WebScraping/webscrap.ipynb) | [`companies_info.csv`](WebScraping/companies_info.csv) (40 × 8) | Scrapes company records across 10 pages with `BeautifulSoup`, custom headers, and fault-tolerant parsing. |

### CSV Datasets Reference

| File | Rows × Cols | Primary Technique |
| :--- | :---: | :--- |
| [`aug_train.csv`](CSV/aug_train.csv) | 19,158 × 14 | `index_col`, `usecols`, `dtype`, `na_values`, `chunksize` |
| [`IPL Matches 2008-2020.csv`](CSV/IPL%20Matches%202008-2020.csv) | 816 × 17 | `parse_dates`, `converters` |
| [`movie_titles_metadata.tsv`](CSV/movie_titles_metadata.tsv) | 617 × 6 | `sep='\t'`, explicit `names=[...]` |
| [`zomato.csv`](CSV/zomato.csv) | 9,551 × 21 | `encoding='latin-1'` |
| [`student_placement.csv`](CSV/student_placement.csv) | 500 × 4 | Baseline tabular ingestion |
| [`test.csv`](CSV/test.csv) | 5 × 15 | `header=1` offset correction |

### `pd.read_csv()` Parameter Reference

| Technique | Parameter | Purpose |
| :--- | :--- | :--- |
| Remote Loading | `requests` + `StringIO` | Streams CSV text directly from web URLs into memory |
| Custom Delimiters | `sep='\t'`, `names=[...]` | Parses TSVs and assigns missing header names |
| Index & Header Shift | `index_col`, `header=1`, `nrows` | Promotes an ID column to index and skips metadata/blank rows |
| Memory & Types | `usecols`, `dtype`, `chunksize=5000` | Filters columns, downcasts types, and streams large files in batches |
| Encoding & Bad Lines | `encoding='latin-1'`, `error_bad_lines=False` | Prevents decode errors and skips malformed rows (`on_bad_lines='skip'` in modern Pandas) |
| Dates, Nulls & Transforms | `parse_dates`, `na_values`, `converters` | Parses `datetime64`, maps placeholder strings to `NaN`, cleans values on read |

---

## Phase 2: EDA & Data Cleaning (Completed)

### Initial Data Audit — 7 Diagnostic Questions

**Notebook:** [`Understanding of Data/dta.ipynb`](Understanding%20of%20Data/dta.ipynb) · **Dataset:** [`books.csv`](Understanding%20of%20Data/books.csv) (650 × 8)

| # | Question | Method | Purpose / Finding |
| :-: | :--- | :--- | :--- |
| 1 | How big is the data? | `df.shape` | Confirms row and column counts (`650 × 8`). |
| 2 | How does the data look? | `df.sample(5)` | Random sampling avoids ordering bias from `head()`. |
| 3 | What are the column data types? | `df.dtypes`, `df.info()` | Identifies numeric vs string columns (e.g., `Price` stored with `$`). |
| 4 | Are there missing values? | `df.isnull().sum()` | Checks null counts per column (`0` nulls in `books.csv`). |
| 5 | What is the statistical summary? | `df.describe()` | Mean rating `4.64`, IQR `4.5–4.8`, years `2009–2021`. |
| 6 | Are there duplicate rows? | `df.duplicated().sum()` | Verifies exact duplicates (`0` found). |
| 7 | Are numerical columns correlated? | `df.corr(numeric_only=True)` | Linear correlation (`User Rating` vs `Year`: `0.291`). |

### Notebooks

| Directory / Notebook | Dataset / Output | What It Does |
| :--- | :--- | :--- |
| [`Understanding of Data/dta.ipynb`](Understanding%20of%20Data/dta.ipynb) | [`books.csv`](Understanding%20of%20Data/books.csv) (650 × 8) | Performs the 7-question structural and statistical audit above. |
| [`UniVariate Analysis/Uni_alys.ipynb`](UniVariate%20Analysis/Uni_alys.ipynb) | [`output.csv`](UniVariate%20Analysis/output.csv) (656 × 17) | Removes redundant index columns and plots single-feature categorical counts/shares and numerical distributions/outliers. |
| [`Bi or MultiVariate Analysis/bi_multi_variate.ipynb`](Bi%20or%20MultiVariate%20Analysis/bi_multi_variate.ipynb) | `tips`, `flights`, `iris` | Explores multi-variable relationships using scatter, pair, bar, box, line, heatmap, and clustermap plots. |
| [`Pandas Profiling/Pandas_prof.ipynb`](Pandas%20Profiling/Pandas_prof.ipynb) | [`tips_report.html`](Pandas%20Profiling/tips_report.html) | Generates an automated standalone HTML profiling report using `ydata_profiling`. |

---

## Phase 3: Feature Engineering (In Progress)

> **Data Leakage Rule:** Split first (`train_test_split`), fit transformers on `X_train` only, then apply `transform()` to both `X_train` and `X_test`.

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

#### High-Cardinality Encoding (Planned)

- **Target / Mean Encoding:** Replaces categories with target mean (use out-of-fold / smoothing to prevent leakage).
- **Frequency / Count Encoding:** Replaces categories with training-set frequency.
- **Binary Encoding:** Encodes integers as binary digits across fewer columns.
- **Rare-Category Grouping:** Buckets infrequent categories into `"Other"` before One-Hot Encoding.

### 3. Planned Phase 3 Topics

| Topic | Techniques | Purpose |
| :--- | :--- | :--- |
| Missing Value Imputation | `SimpleImputer`, `KNNImputer`, `IterativeImputer` | Handles missing values without dropping rows |
| Outlier Handling | Z-score, IQR capping/trimming, Winsorization | Reduces distortion in linear and distance-based models |
| Distribution Transforms | Log, Reciprocal, Sqrt, Box-Cox, Yeo-Johnson, Binning | Reduces skewness and captures non-linear ranges |
| Feature Construction & Selection | Ratios, variance threshold, correlation/mutual info | Adds predictive signal and removes redundant features |
| Pipelines | `ColumnTransformer`, `Pipeline` | Ensures reproducible, leakage-free preprocessing |

---

## Quick Reference

### Plot Selection

| Scenario | Plot(s) | Purpose |
| :--- | :--- | :--- |
| 1 Categorical | `sns.countplot()`, `plt.pie(autopct=...)` | Counts and percentage shares |
| 1 Numerical | `sns.displot(kde=True)`, `sns.boxplot()` | Distribution, median, IQR, outliers |
| Num × Num | `sns.scatterplot(hue, style)`, `sns.pairplot()` | Correlations, clusters, pairwise separability |
| Num × Cat | `sns.barplot()`, `sns.boxplot()`, `sns.lineplot()` | Group means, spread, ordered time trends |
| Cat × Cat / Matrix | `pd.crosstab()` → `heatmap` / `clustermap` | Frequencies and hierarchical similarity |

### Models & Feature Scaling

| Require Scaling | Scale-Invariant |
| :--- | :--- |
| Linear / Logistic Regression | Decision Tree |
| K-Nearest Neighbors (KNN) | Random Forest |
| Support Vector Machines (SVM) | Gradient Boosting / XGBoost / LightGBM |
| K-Means / Hierarchical Clustering | Naive Bayes |
| PCA & Neural Networks | |

### Scaler & Encoder Selection

| Situation | Choice | Note |
| :--- | :--- | :--- |
| Gaussian-like data | `StandardScaler` | Mean `0`, Std `1` |
| Bounded `[0, 1]` range | `MinMaxScaler` | Sensitive to outliers |
| Strong outliers present | `RobustScaler` | Uses median and IQR |
| Sparse matrix (mostly zeros) | `MaxAbsScaler` | Scales to `[-1, 1]`, preserves zeros |
| Centered bounded range `[-1, 1]` | Mean Normalization | Centers around `0` |
| Ordinal data (`Low < Med < High`) | `OrdinalEncoder` | Explicitly specify `categories=[...]` |
| Nominal data (`Delhi`, `Mumbai`) | `OneHotEncoder` | `drop='first'` for linear models |
| Target variable (`y`) | `LabelEncoder` | Use for `y` only |
| High-cardinality nominal | Target / Frequency / Binary | Avoids curse of dimensionality |

### Data Leakage Workflow

```text
Raw Data ──► train_test_split() ──► fit(X_train) ──► transform(X_train) & transform(X_test)
```

---

## Skills Tracker

### Phase 1 — Data Gathering & Ingestion (Completed · 7/7)

- [x] Loading local and remote delimited files (`CSV`, `TSV`) with custom delimiters and header alignment
- [x] Resolving character encoding errors (`latin-1`) and skipping malformed rows
- [x] Optimizing ingestion memory via `usecols`, `dtype`, and `chunksize`
- [x] Parsing dates and applying in-flight `converters` and custom `na_values`
- [x] Reading nested local `JSON` files, live JSON endpoints, and querying `MySQL` via `read_sql_query()`
- [x] Building paginated REST API harvesters with `.env` secret management
- [x] Scraping multi-page HTML listings with `BeautifulSoup` (`lxml`) and custom request headers

### Phase 2 — EDA & Data Cleaning (Completed · 5/5)

- [x] Running the 7-question structural dataset audit (`shape`, `sample`, `info`, `isnull`, `describe`, `duplicated`, `corr`)
- [x] Removing index-export artifacts (`Unnamed: 0`) and inspecting column bounds
- [x] Visualizing univariate categorical (`countplot`, `pie`) and numerical (`histplot`, `displot` + KDE, `boxplot`) distributions
- [x] Analyzing bi-/multivariate relationships (`scatterplot`, `barplot`, `lineplot`, `pairplot`, `crosstab` + `heatmap`/`clustermap`)
- [x] Generating automated interactive HTML EDA reports via `ydata_profiling`

### Phase 3 — Feature Engineering (In Progress · 2/8)

- [x] Standardization (`StandardScaler`) — implementation, distribution plots, model accuracy & outlier analysis
- [x] Normalization concepts — all 4 general types (`MinMaxScaler`, Mean Normalization, `MaxAbsScaler`, `RobustScaler`)
- [ ] Categorical encoding *(current)* — `OrdinalEncoder`, `OneHotEncoder`, `LabelEncoder`, dummy variable trap
- [ ] High-cardinality encoding — Target/Mean, Frequency, Binary encoding
- [ ] Missing value imputation strategies (`SimpleImputer`, `KNNImputer`, `IterativeImputer`)
- [ ] Outlier detection & handling (IQR, Z-score, Winsorization)
- [ ] Mathematical & distribution transforms (log, reciprocal, Box-Cox, Yeo-Johnson, binning)
- [ ] Composable preprocessing with `scikit-learn` `ColumnTransformer` and `Pipeline`
