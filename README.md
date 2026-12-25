<div align="center">

# Exploring ML 🧠

*A hands-on Machine Learning journey — from raw data ingestion and EDA to feature engineering and production-ready models.*

![Current Phase](https://img.shields.io/badge/Phase_3-Feature_Engineering_(Encoding)-2979FF?style=for-the-badge)
![Progress](https://img.shields.io/badge/Progress-2%2F5_Phases_Completed-00C853?style=for-the-badge)
![Notebooks](https://img.shields.io/badge/Notebooks-11-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Datasets](https://img.shields.io/badge/Unique_Datasets-12-3776AB?style=flat-square&logo=pandas&logoColor=white)

[Roadmap](#roadmap) · [Architecture](#architecture) · [Phase 1: Ingestion](#phase-1) · [Phase 2: EDA](#phase-2) · [Phase 3: Feature Engineering](#phase-3) · [Cheat Sheet](#cheat-sheet) · [Skills](#skills)

</div>

> **Why this README?** Designed as a living **quick-revision handbook** alongside my notebooks. Concepts I've mastered conceptually (even without a full code notebook) are documented here too so nothing slips during revision.

---

<a id="roadmap"></a>
## ML Learning Roadmap

Progressing sequentially through the end-to-end Machine Learning lifecycle. **Phases 1 & 2** are complete; in **Phase 3**, **Feature Scaling** is done and I am currently learning **Categorical Encoding**.

```mermaid
flowchart LR
    P1["✓ Phase 1<br/>Data Gathering"] --> P2["✓ Phase 2<br/>EDA & Cleaning"]
    P2 --> P3["● Phase 3<br/>Feature Engineering<br/>(Scaling ✓ · Encoding ●)"]
    P3 --> P4["Phase 4<br/>Model Building"]
    P4 --> P5["Phase 5<br/>Deployment"]

    style P1 fill:#00c853,stroke:#007e33,color:#fff,stroke-width:1.5px
    style P2 fill:#00c853,stroke:#007e33,color:#fff,stroke-width:1.5px
    style P3 fill:#2979ff,stroke:#0d47a1,color:#fff,stroke-width:2px
    style P4 fill:#f1f5f9,stroke:#94a3b8,color:#475569
    style P5 fill:#f1f5f9,stroke:#94a3b8,color:#475569
```

| Phase | Stage | Status | Core Focus | Artifacts |
| :---: | :--- | :---: | :--- | :---: |
| **1** | **Data Gathering & Ingestion** | Completed | CSV/TSV, JSON, MySQL, REST APIs, and HTML web scraping | 4 Notebooks · 9 Data Files |
| **2** | **EDA & Data Cleaning** | Completed | Data profiling, column pruning, univariate & multivariate plots | 4 Notebooks · 3 Files |
| **3** | **Feature Engineering** | **Current** | **Scaling ✓** · **Encoding ●** · Imputation · Outliers · Transforms | 3 Notebooks · 1 Dataset |
| **4** | **Model Building & Evaluation** | Planned | Supervised & unsupervised models, cross-validation, tuning | — |
| **5** | **Deployment** | Planned | Serialization, API serving, and pipeline automation | — |

---

<a id="architecture"></a>
## End-to-End Learning Flow (Phases 1 → 3)

```mermaid
graph LR
    subgraph P1["Phase 1 · Ingestion"]
        A1["CSV / TSV<br/>working_with_csv.ipynb"]
        A2["JSON & MySQL<br/>working_with_json_and_sql.ipynb"]
        A3["REST API<br/>API.ipynb"]
        A4["Web Scraping<br/>webscrap.ipynb"]
    end

    subgraph P2["Phase 2 · EDA & Cleaning"]
        B1["Data Audit<br/>dta.ipynb"]
        B2["Univariate<br/>Uni_alys.ipynb"]
        B3["Bi / Multivariate<br/>bi_multi_variate.ipynb"]
        B4["Auto Profiling<br/>Pandas_prof.ipynb"]
    end

    subgraph P3["Phase 3 · Feature Engineering"]
        C1["✓ Standardization<br/>standardization.ipynb · std.ipynb"]
        C2["✓ Normalization<br/>(Conceptual · 4 Types)"]
        C3["● Categorical Encoding<br/>(Current Focus)"]
    end

    P1 --> P2 --> P3

    style P1 fill:#f0fdf4,stroke:#86efac,color:#14532d
    style P2 fill:#f0fdf4,stroke:#86efac,color:#14532d
    style P3 fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a,stroke-width:2px
```

---

<a id="phase-1"></a>
## Phase 1: Data Gathering & Ingestion (Completed)

Extracting real-world data across flat files, semi-structured payloads, relational databases, paginated APIs, and live web pages into clean Pandas DataFrames.

| Module | Notebook | Data / Output | Core Techniques |
| :--- | :--- | :--- | :--- |
| **Delimited Files** | [`CSV/working_with_csv.ipynb`](CSV/working_with_csv.ipynb) | 6 datasets (`19k+` rows max) | Custom delimiters, encoding fixes, chunked reading, `parse_dates`, `converters` |
| **JSON & Relational DB** | [`JSON & SQL/working_with_json_and_sql.ipynb`](JSON%20%26%20SQL/working_with_json_and_sql.ipynb) | [`train.json`](JSON%20%26%20SQL/train.json) (39,774 recipes) | Nested JSON loading, live API JSON, MySQL queries via `read_sql_query()` |
| **REST APIs** | [`Fetching from API/API.ipynb`](Fetching%20from%20API/API.ipynb) | [`cric_ply.csv`](Fetching%20from%20API/cric_ply.csv) (1,525 × 3) | `.env` secret management, 60-page offset pagination, batch `pd.concat()` |
| **Web Scraping** | [`WebScraping/webscrap.ipynb`](WebScraping/webscrap.ipynb) | [`companies_info.csv`](WebScraping/companies_info.csv) (40 × 8) | Browser headers, `BeautifulSoup` + `lxml`, CSS selectors, fault-tolerant parsing |

<details>
<summary><b>CSV Datasets & <code>pd.read_csv()</code> Parameter Reference</b></summary>

| File | Rows × Cols | Purpose in Learning |
| :--- | :---: | :--- |
| [`aug_train.csv`](CSV/aug_train.csv) | 19,158 × 14 | HR analytics for `index_col`, `usecols`, `dtype` downcasting, `na_values`, and `chunksize` |
| [`IPL Matches 2008-2020.csv`](CSV/IPL%20Matches%202008-2020.csv) | 816 × 17 | Match logs for `parse_dates` and in-flight value standardization via `converters` |
| [`movie_titles_metadata.tsv`](CSV/movie_titles_metadata.tsv) | 617 × 6 | Headerless TSV for `sep='\t'` and explicit column naming (`names=[...]`) |
| [`zomato.csv`](CSV/zomato.csv) | 9,551 × 21 | Non-UTF-8 restaurant records resolving `UnicodeDecodeError` with `encoding='latin-1'` |
| [`student_placement.csv`](CSV/student_placement.csv) | 500 × 4 | Compact tabular dataset (IQ, CGPA, placement) for baseline ingestion checks |
| [`test.csv`](CSV/test.csv) | 5 × 15 | Leading blank offset row handled with `header=1` |

| Technique | Parameter | What It Solves |
| :--- | :--- | :--- |
| **Remote Loading** | `requests` + `StringIO` | Streams CSV text directly from web URLs into memory |
| **Custom Delimiters** | `sep='\t'`, `names=[...]` | Parses TSVs and assigns missing header names |
| **Index & Header Shift** | `index_col`, `header=1`, `nrows` | Promotes an ID column to index and skips metadata/blank leading lines |
| **Memory & Types** | `usecols`, `dtype`, `chunksize=5000` | Filters columns, downcasts types, and streams large files in batches |
| **Encoding & Bad Lines** | `encoding='latin-1'`, `error_bad_lines=False` | Prevents decode crashes and skips malformed delimiter rows *(modern Pandas: `on_bad_lines='skip'`)* |
| **Dates, Nulls & Transforms** | `parse_dates`, `na_values`, `converters` | Parses `datetime64`, maps placeholder strings to `NaN`, and cleans values on read |

</details>

<details>
<summary><b>JSON, SQL, API Harvesting & Web Scraping Pipelines</b></summary>

1. **JSON & SQL (`working_with_json_and_sql.ipynb`):**
   - Loads nested ingredient arrays from [`train.json`](JSON%20%26%20SQL/train.json) and live currency exchange payloads via `pd.read_json()`.
   - Connects to a local MySQL `world` database using `mysql.connector` and executes SQL directly into DataFrames via `pd.read_sql_query()`.

2. **Paginated REST API (`API.ipynb`):**
   ```text
   .env (CRICAPI_KEY) ──► python-dotenv ──► Loop offset 0..59 ──► JSON['data'] ──► pd.concat() ──► cric_ply.csv
   ```
   - Keeps credentials outside source code, iterates across 60 offset requests, strips redundant ID columns, and exports merged records.

3. **Web Scraping (`webscrap.ipynb`):**
   ```text
   AmbitionBox Pages 1..10 (custom User-Agent) ──► BeautifulSoup (lxml) ──► CSS / div.mb-5 parsing ──► companies_info.csv
   ```
   - Mimics browser headers (`User-Agent`, `Accept`, `Accept-Language`) to avoid access blocks.
   - Extracts company `name`, `industry & locations`, `rating`, `reviews`, `salaries`, `interviews`, and `jobs` with `try/except AttributeError` guards and `.strip()` normalization; verifies card counts with `[data-testid^="loc-company-card-"]`.

</details>

---

<a id="phase-2"></a>
## Phase 2: Exploratory Data Analysis & Data Cleaning (Completed)

Systematically auditing raw datasets, pruning structural artifacts, uncovering distributions and outliers, mapping multi-variable relationships, and automating statistical profiling before feature transformation.

### 1. Understanding of Data — Initial 7-Step Audit

**Notebook:** [`Understanding of Data/dta.ipynb`](Understanding%20of%20Data/dta.ipynb) · **Dataset:** [`books.csv`](Understanding%20of%20Data/books.csv) (650 × 8)

| # | Diagnostic Question | Method Used | Insight Surfaced on `books.csv` |
| :-: | :--- | :--- | :--- |
| **1** | How big is the data? | `df.shape` | Confirmed 650 rows and 8 attributes |
| **2** | How does the data look? | `df.sample(5)` | Random sampling avoids `head()` ordering bias |
| **3** | What are the column data types? | `df.dtypes`, `df.info()` | Identified numeric (`float64`, `int64`) vs string fields (`Price` stored with `$`) |
| **4** | Are there missing values? | `df.isnull().sum()` | Verified zero nulls across all 8 columns |
| **5** | What is the statistical summary? | `df.describe()` | Mean rating `4.64`, IQR `4.5–4.8`, years spanning `2009–2021` |
| **6** | Are there duplicate rows? | `df.duplicated().sum()` | Confirmed 0 exact duplicate records |
| **7** | Are numerical columns correlated? | `df.corr(numeric_only=True)` | Measured linear correlation (`User Rating` vs `Year`: `0.291`) |

### 2. Univariate Analysis — Single-Feature Distributions

**Notebook:** [`UniVariate Analysis/Uni_alys.ipynb`](UniVariate%20Analysis/Uni_alys.ipynb) · **Dataset:** [`output.csv`](UniVariate%20Analysis/output.csv) (656 × 17 cricket stats)

Drops redundant exported index columns (`Unnamed: 0`, `Unnamed: 0.1`) to isolate 14 meaningful attributes, then analyzes categorical and numerical distributions independently.

| Feature Type | Visualizations & Checks | Purpose |
| :--- | :--- | :--- |
| **Categorical** (`output`) | `sns.countplot()`, `value_counts().plot(kind="pie")`, `plt.pie(..., autopct="%1.1f%%")` | Compares class counts and exact percentage shares across categories |
| **Numerical** (`Ave`, `SR`, `Mat`, `Runs`) | `sns.histplot()`, `sns.displot(..., kde=True)`, `sns.boxplot()`, `.min()` / `.max()` | Inspects skewness, density curves (KDE), IQR spread, bounds (`SR`: `0.0–183.33`), and extreme outliers |

### 3. Bi- & Multivariate Analysis — Feature Relationships

**Notebook:** [`Bi or MultiVariate Analysis/bi_multi_variate.ipynb`](Bi%20or%20MultiVariate%20Analysis/bi_multi_variate.ipynb) · **Datasets:** Seaborn `tips`, `flights`, `iris`

| Variable Pairing | Technique | What It Reveals |
| :--- | :--- | :--- |
| **Numerical × Numerical** | `sns.scatterplot(..., hue, style)`, `sns.pairplot(..., hue)` | Linear/cluster trends (`total_bill` vs `tip`) and all-pairs feature separability (`iris` species) |
| **Numerical × Categorical** | `sns.barplot()`, `sns.boxplot()`, `sns.lineplot()` | Category means with confidence intervals (`day` vs `total_bill`/`tip`), class spread, and time trends (`year` vs `passengers`) |
| **Categorical × Categorical** | `pd.crosstab()` + `sns.heatmap()`, `sns.clustermap()` | Contingency frequencies (`sex`/`size` vs `smoker`) and hierarchical similarity clustering |
| **Pivoted Matrix** | `flights.pivot_table()` + `sns.heatmap()` | Monthly seasonal passenger intensity across years |

### 4. Automated Profiling — Rapid EDA Reports

**Notebook:** [`Pandas Profiling/Pandas_prof.ipynb`](Pandas%20Profiling/Pandas_prof.ipynb) · **Artifact:** [`tips_report.html`](Pandas%20Profiling/tips_report.html)

Uses `ydata_profiling.ProfileReport` on the `tips` dataset to generate a standalone interactive HTML audit summarizing variable types, distributions, correlations, interactions, and data quality alerts in one command.

---

<a id="phase-3"></a>
## Phase 3: Feature Engineering (Current Focus)

With ingestion and EDA complete, **Phase 3** transforms raw features into model-ready inputs. Feature Transformation starts with **Feature Scaling** (numerical data) and **Categorical Encoding** (categorical data), expanding into deeper preprocessing techniques.

```mermaid
flowchart TD
    FE["Phase 3: Feature Engineering"] --> FS["1. Feature Scaling (Numerical) ✓"]
    FE --> CE["2. Categorical Encoding ●"]
    FE --> UP["3. More Transformations (Planned)"]

    FS --> STD["Standardization<br/>Z-Score (StandardScaler)"]
    FS --> NORM["Normalization<br/>Min-Max · Mean · MaxAbs · Robust"]

    CE --> ORD["Ordinal Encoding<br/>(Order Matters)"]
    CE --> OHE["One-Hot Encoding<br/>(Nominal / No Order)"]
    CE --> LBL["Label Encoding<br/>(Target Variable y)"]
    CE --> ADV["High-Cardinality<br/>Target · Frequency · Binary"]

    UP --> IMP["Imputation & Outliers"]
    UP --> MATH["Power / Log & Binning"]
    UP --> PIPE["ColumnTransformer & Pipeline"]

    style FE fill:#1e3a8a,stroke:#1e40af,color:#fff
    style FS fill:#00c853,stroke:#007e33,color:#fff
    style CE fill:#2979ff,stroke:#0d47a1,color:#fff
    style UP fill:#f1f5f9,stroke:#94a3b8,color:#475569
```

---

### 1. Feature Scaling — Numerical Data (Completed)

Feature scaling puts numerical features on a comparable scale so features with large magnitudes (e.g., `EstimatedSalary: 15,000–150,000`) do not dominate smaller features (e.g., `Age: 18–60`).

> **Golden Rule (Avoid Data Leakage):** Always split the data **first**, then call `scaler.fit(X_train)` on the **training set only**, and apply `scaler.transform()` to both `X_train` and `X_test`.

#### A. Standardization vs. Normalization (Quick Revision Table)

| Family | Method | Scikit-learn Class | Formula | Output / Property | Best Used When |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Standardization** | **Z-Score Scaling** | `StandardScaler` | $x' = \frac{x - \mu}{\sigma}$ | Mean = `0`, Std = `1` (unbounded) | Normal-like distributions, Logistic/Linear Regression, SVM, KNN, PCA, Neural Nets |
| **Normalization** | **Min-Max Scaling** *(most popular)* | `MinMaxScaler` | $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$ | Bounded `[0, 1]` | When exact min/max bounds are known (e.g., image pixels, Neural Nets); sensitive to outliers |
| **Normalization** | **Mean Normalization** | *(custom / manual)* | $x' = \frac{x - \mu}{x_{\max} - x_{\min}}$ | Centered around `0`, within `[-1, 1]` | When centered features with bounded range are desired |
| **Normalization** | **Max Absolute Scaling** | `MaxAbsScaler` | $x' = \frac{x}{\lvert x_{\max} \rvert}$ | Bounded `[-1, 1]`, keeps zeros `0` | Sparse datasets (e.g., TF-IDF, bag-of-words) |
| **Normalization** | **Robust Scaling** | `RobustScaler` | $x' = \frac{x - \text{median}}{\text{IQR}}$ | Median = `0`, IQR = `1` | Datasets with **strong outliers** |

> **Why is `normalization.ipynb` empty?** Min-Max scaling is mathematically straightforward to apply directly, so I focused my hands-on coding notebooks on Standardization's behavior, distribution checks, model accuracy impact, and outlier sensitivity — while documenting all 4 Normalization types above for complete revision.

#### B. Feature Scaling Notebooks & Key Findings

| Notebook | Dataset | What It Covers |
| :--- | :--- | :--- |
| [`Feature Engineering/Standardization/standardization.ipynb`](Feature%20Engineering/Standardization/standardization.ipynb) | [`Social_Network_Ads.csv`](Feature%20Engineering/Standardization/Social_Network_Ads.csv) (400 rows) | `train_test_split`, `StandardScaler` (`fit`/`transform`), before vs. after scatter & KDE plots |
| [`Standardization/std.ipynb`](Standardization/std.ipynb) | [`Social_Network_Ads.csv`](Standardization/Social_Network_Ads.csv) (400 rows) | Extended comparison: `scaler.mean_`, `.describe()` check (`mean=0, std=1`), **model accuracy impact**, and **effect of outliers** |
| [`Feature Engineering/Normalization/normalization.ipynb`](Feature%20Engineering/Normalization/normalization.ipynb) | — | Empty placeholder notebook (concepts & formulas documented above) |

**Observed Model Impact (`std.ipynb`):**
- **`LogisticRegression`:** `0.658` → **`0.867`** (+20.8% accuracy after `StandardScaler`)
- **`DecisionTreeClassifier`:** `0.875` → `0.875` (unchanged — tree splits are scale-invariant)
- **Outlier Effect:** Extreme synthetic points (`Age: 5, 90, 95`, `Salary: 1000, 250000, 350000`) visibly pull `StandardScaler` mean/std; shape stays preserved, outliers remain outliers.

---

### 2. Categorical Encoding — Categorical Data (Currently Learning)

Machine learning algorithms require numerical inputs. Encoding converts categorical text labels into numbers based on whether **order matters**.

| Data Type | Meaning | Encoding Method | Scikit-learn / Pandas | Example | Key Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Ordinal** | Categories have a **meaningful rank / order** | **Ordinal Encoding** | `OrdinalEncoder(categories=[...])` | `Low < Medium < High` → `0, 1, 2` | Explicitly pass `categories` order; don't rely on alphabetical sorting |
| **Nominal** | Categories have **no inherent order** | **One-Hot Encoding** | `OneHotEncoder()` / `pd.get_dummies()` | `City: {Delhi, Mumbai, Pune}` → binary columns | Use `drop='first'` for linear models to avoid the **dummy variable trap** (multicollinearity) |
| **Target (`y`)** | Output class labels (classification) | **Label Encoding** | `LabelEncoder()` | `Purchased: {No, Yes}` → `0, 1` | Use **only** for the target column `y`, not nominal input features `X` |

<details>
<summary><b>Planned Encoding Methods for High-Cardinality Data</b></summary>

When a nominal feature has dozens or hundreds of unique categories, One-Hot Encoding causes the *curse of dimensionality*. Strategies to learn next:

- **Target / Mean Encoding:** Replaces each category with the mean of the target variable `y` for that category *(must use out-of-fold / smoothing to avoid leakage & overfitting)*.
- **Frequency / Count Encoding:** Replaces each category with how often it appears in the training set.
- **Binary Encoding:** Maps integers to binary digits across fewer columns ($\lceil \log_2(k) \rceil$ columns instead of $k$).
- **Rare-Category Grouping:** Buckets infrequent categories into `"Other"` before One-Hot Encoding.

</details>

---

### 3. Upcoming Topics in Phase 3 (Planned)

| Topic | Techniques to Cover | Why It Matters |
| :--- | :--- | :--- |
| **Missing Value Imputation** | `SimpleImputer`, `KNNImputer`, `IterativeImputer`, missing indicators | Handles `NaN` values cleanly without dropping valuable rows |
| **Outlier Handling** | Z-score method, IQR capping/trimming, percentile Winsorization | Reduces distortion in linear/distance-based models |
| **Function & Power Transforms** | Log, Reciprocal, Square Root, **Box-Cox** (`> 0`), **Yeo-Johnson** (any real) | Makes skewed numerical distributions closer to Gaussian |
| **Discretization / Binning** | Uniform, quantile, k-means binning (`KBinsDiscretizer`) | Captures non-linear effects and groups continuous ranges |
| **Feature Construction & Selection** | Domain ratios/interactions, variance threshold, correlation/mutual info | Adds predictive signal and removes noisy/redundant features |
| **Preprocessing Pipelines** | `ColumnTransformer`, `Pipeline`, `make_pipeline` | Keeps transformations reproducible, clean, and leakage-free |

---

<a id="cheat-sheet"></a>
## Quick Revision Cheat Sheet

<details>
<summary><b>30-Second Decision Guide (Phases 1 → 3)</b></summary>

- **Which plot should I pick?**
  - **1 Categorical:** `countplot` (counts) · `pie` with `autopct` (share)
  - **1 Numerical:** `displot(kde=True)` (shape/skew) · `boxplot` (median, IQR, outliers)
  - **Num × Num:** `scatterplot(..., hue, style)` · `pairplot`
  - **Num × Cat:** `barplot` (means) · `boxplot` (spread) · `lineplot` (ordered time)
  - **Cat × Cat / Matrix:** `pd.crosstab()` → `heatmap`/`clustermap` · `pivot_table()` → `heatmap`
- **Which models need Feature Scaling?**
  - **Need Scaling:** Linear/Logistic Regression, KNN, SVM, K-Means, PCA, Neural Networks (gradient descent / distance-based)
  - **Don't Need Scaling:** Decision Tree, Random Forest, Gradient Boosting / XGBoost / LightGBM (split-based)
- **Standardization vs. Normalization?**
  - **Unsure / normal-ish data:** Start with `StandardScaler`
  - **Need fixed `[0, 1]` range:** `MinMaxScaler`
  - **Strong outliers present:** `RobustScaler`
  - **Sparse matrix (mostly zeros):** `MaxAbsScaler`
- **Which Encoder should I pick?**
  - **Order matters (input `X`):** `OrdinalEncoder`
  - **No order (input `X`):** `OneHotEncoder` (consider `drop='first'` for linear models)
  - **Target column (`y`):** `LabelEncoder`
- **Leakage check:** Always `train_test_split` → `fit(X_train)` → `transform(X_train)` & `transform(X_test)`.

</details>

---

<a id="skills"></a>
## Skills & Progress Tracker

<details>
<summary><b>Phase 1 — Data Gathering & Ingestion (Completed · 7/7)</b></summary>

- [x] Loading local and remote delimited files (`CSV`, `TSV`) with custom delimiters and header alignment
- [x] Resolving character encoding errors (`latin-1`) and skipping malformed rows
- [x] Optimizing ingestion memory via `usecols`, `dtype`, and `chunksize`
- [x] Parsing dates and applying in-flight `converters` and custom `na_values`
- [x] Reading nested local `JSON` files, live JSON endpoints, and querying `MySQL` via `read_sql_query()`
- [x] Building paginated REST API harvesters with `.env` secret management
- [x] Scraping multi-page HTML listings with `BeautifulSoup` (`lxml`) and custom request headers

</details>

<details>
<summary><b>Phase 2 — EDA & Data Cleaning (Completed · 5/5)</b></summary>

- [x] Running the 7-step structural dataset audit (`shape`, `sample`, `info`, `isnull`, `describe`, `duplicated`, `corr`)
- [x] Removing index-export artifacts (`Unnamed: 0`) and inspecting column bounds
- [x] Visualizing univariate categorical (`countplot`, `pie`) and numerical (`histplot`, `displot` + KDE, `boxplot`) distributions
- [x] Analyzing bi-/multivariate relationships (`scatterplot`, `barplot`, `lineplot`, `pairplot`, `crosstab` + `heatmap`/`clustermap`)
- [x] Generating automated interactive HTML EDA reports via `ydata_profiling`

</details>

<details open>
<summary><b>Phase 3 — Feature Engineering (In Progress · 2/8)</b></summary>

- [x] Standardization (`StandardScaler`) — implementation, distribution plots, model accuracy & outlier analysis
- [x] Normalization concepts — all 4 general types (`MinMaxScaler`, Mean Normalization, `MaxAbsScaler`, `RobustScaler`)
- [ ] Categorical encoding *(current)* — `OrdinalEncoder`, `OneHotEncoder`, `LabelEncoder`, dummy variable trap
- [ ] High-cardinality encoding — Target/Mean, Frequency, Binary encoding
- [ ] Missing value imputation strategies (`SimpleImputer`, `KNNImputer`, `IterativeImputer`)
- [ ] Outlier detection & handling (IQR, Z-score, Winsorization)
- [ ] Mathematical & distribution transforms (log, reciprocal, Box-Cox, Yeo-Johnson, binning)
- [ ] Composable preprocessing with `scikit-learn` `ColumnTransformer` and `Pipeline`

</details>
