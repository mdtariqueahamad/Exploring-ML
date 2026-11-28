<div align="center">

# Exploring ML 🧠

*A hands-on Machine Learning journey — documenting each stage from raw data ingestion to production models.*

![Current Phase](https://img.shields.io/badge/Phase_3-Feature_Engineering-2979FF?style=flat)
![Progress](https://img.shields.io/badge/Progress-2%2F5_Phases_Completed-00C853?style=flat)
![Notebooks](https://img.shields.io/badge/Notebooks-8-F37626?style=flat&logo=jupyter&logoColor=white)
![Datasets](https://img.shields.io/badge/Datasets-11-3776AB?style=flat&logo=pandas&logoColor=white)

[Roadmap](#roadmap) · [Architecture](#architecture) · [Phase 1: Data Gathering](#phase-1) · [Phase 2: EDA & Cleaning](#phase-2) · [Phase 3: Feature Engineering](#phase-3) · [Skills](#skills)

</div>

---

<a id="roadmap"></a>
## ML Learning Roadmap

Progressing sequentially through the end-to-end Machine Learning lifecycle. **Phase 1** and **Phase 2** are complete; I am currently entering **Phase 3: Feature Engineering**.

```mermaid
flowchart LR
    P1["✓ Phase 1<br/>Data Gathering"] --> P2["✓ Phase 2<br/>EDA & Cleaning"]
    P2 --> P3["● Phase 3<br/>Feature Engineering"]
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
| **1** | **Data Gathering & Ingestion** | Completed | CSV/TSV, JSON, MySQL, REST APIs, and HTML web scraping | 4 Notebooks · 9 Files |
| **2** | **EDA & Data Cleaning** | Completed | Data profiling, column pruning, univariate & multivariate plots | 4 Notebooks · 3 Files |
| **3** | **Feature Engineering** | **Current** | Scaling, encoding, imputation, outlier handling, feature creation | *In Progress* |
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

    P3["Phase 3 · Feature Engineering<br/>(Current Focus)"]

    P1 --> P2 --> P3

    style P1 fill:#f0fdf4,stroke:#86efac,color:#14532d
    style P2 fill:#f0fdf4,stroke:#86efac,color:#14532d
    style P3 fill:#eff6ff,stroke:#3b82f6,color:#1e3a8a,stroke-width:2px
```

---

<a id="phase-1"></a>
## Phase 1: Data Gathering & Ingestion (Completed)

Covers extracting real-world data across flat files, semi-structured payloads, relational databases, paginated APIs, and live web pages into clean Pandas DataFrames.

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

Focuses on systematically auditing raw datasets, pruning structural artifacts, uncovering distributions and outliers, mapping multi-variable relationships, and automating statistical profiling before feature transformation.

### 1. Understanding of Data — Initial 7-Step Audit

**Notebook:** [`Understanding of Data/dta.ipynb`](Understanding%20of%20Data/dta.ipynb) · **Dataset:** [`books.csv`](Understanding%20of%20Data/books.csv) (650 × 8)

Establishes a repeatable first-pass diagnostic routine on any newly ingested table before touching plots or models:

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

### 2. Univariate Analysis — Single-Feature Distributions

**Notebook:** [`UniVariate Analysis/Uni_alys.ipynb`](UniVariate%20Analysis/Uni_alys.ipynb) · **Dataset:** [`output.csv`](UniVariate%20Analysis/output.csv) (656 × 17 cricket stats)

Begins with structural cleanup—dropping redundant exported index columns (`Unnamed: 0`, `Unnamed: 0.1`) to isolate 14 meaningful attributes—then analyzes categorical and numerical distributions independently.

| Feature Type | Visualizations & Checks | Purpose |
| :--- | :--- | :--- |
| **Categorical** (`output`) | `sns.countplot()`, `value_counts().plot(kind="pie")`, `plt.pie(..., autopct="%1.1f%%")` | Compares class counts and exact percentage shares across categories |
| **Numerical** (`Ave`, `SR`, `Mat`, `Runs`) | `sns.histplot()`, `sns.displot(..., kde=True)`, `sns.boxplot()`, `.min()` / `.max()` | Inspects skewness, density curves (KDE), IQR spread, bounds (`SR`: `0.0–183.33`), and extreme outliers |

---

### 3. Bi- & Multivariate Analysis — Feature Relationships

**Notebook:** [`Bi or MultiVariate Analysis/bi_multi_variate.ipynb`](Bi%20or%20MultiVariate%20Analysis/bi_multi_variate.ipynb) · **Datasets:** Seaborn `tips`, `flights`, `iris`

Explores interactions across two or more variables by pairing plots to feature-type combinations:

| Variable Pairing | Technique | What It Reveals |
| :--- | :--- | :--- |
| **Numerical × Numerical** | `sns.scatterplot(..., hue, style)`, `sns.pairplot(..., hue)` | Linear/cluster trends (`total_bill` vs `tip`) and all-pairs feature separability (`iris` species) |
| **Numerical × Categorical** | `sns.barplot()`, `sns.boxplot()`, `sns.lineplot()` | Category means with confidence intervals (`day` vs `total_bill`/`tip`), class spread, and time trends (`year` vs `passengers`) |
| **Categorical × Categorical** | `pd.crosstab()` + `sns.heatmap()`, `sns.clustermap()` | Contingency frequencies (`sex`/`size` vs `smoker`) and hierarchical similarity clustering |
| **Pivoted Matrix** | `flights.pivot_table()` + `sns.heatmap()` | Monthly seasonal passenger intensity across years |

---

### 4. Automated Profiling — Rapid EDA Reports

**Notebook:** [`Pandas Profiling/Pandas_prof.ipynb`](Pandas%20Profiling/Pandas_prof.ipynb) · **Artifact:** [`tips_report.html`](Pandas%20Profiling/tips_report.html)

Uses `ydata_profiling.ProfileReport` on the `tips` dataset to generate a standalone interactive HTML audit—summarizing variable types, distributions, correlations, interactions, and data quality alerts in a single command.

<details>
<summary><b>Quick Plot Selection Guide (from Phase 2 Practice)</b></summary>

- **1 Categorical:** Bar count (`countplot`) for exact counts · Pie chart (`autopct`) for share of total
- **1 Numerical:** Histogram + KDE (`displot(kde=True)`) for shape/skew · Boxplot (`boxplot`) for median, IQR, and outliers
- **Num + Num:** Scatter plot (`scatterplot`) with `hue`/`style` for up to 4 dimensions · `pairplot` for dataset-wide pairwise scan
- **Num + Cat:** Bar plot (`barplot`) for group averages · Boxplot for distribution comparison · Line plot (`lineplot`) when the axis is ordered time
- **Cat + Cat / Matrix:** `pd.crosstab()` → `heatmap` or `clustermap` · `pivot_table()` → `heatmap`

</details>

---

<a id="phase-3"></a>
## Phase 3: Feature Engineering (Current Focus)

With ingestion and exploratory diagnostics complete, **Phase 3** shifts from understanding raw data to preparing model-ready features:

- **Data Cleaning & Imputation:** Handling missing values, fixing type mismatches (e.g., currency strings like `$17.00`), and treating outliers spotted during EDA
- **Feature Scaling:** Standardization (`StandardScaler`) and normalization (`MinMaxScaler`, `RobustScaler`)
- **Categorical Encoding:** Ordinal encoding, one-hot encoding, and high-cardinality strategies
- **Transformations & Pipelines:** Power/log transforms for skewed distributions, feature construction, and `ColumnTransformer` / `Pipeline` workflows

---

<a id="skills"></a>
## Skills & Progress Tracker

<details open>
<summary><b>Phase 1 — Data Gathering & Ingestion (Completed)</b></summary>

- [x] Loading local and remote delimited files (`CSV`, `TSV`) with custom delimiters and header alignment
- [x] Resolving character encoding errors (`latin-1`) and skipping malformed rows
- [x] Optimizing ingestion memory via `usecols`, `dtype`, and `chunksize`
- [x] Parsing dates and applying in-flight `converters` and custom `na_values`
- [x] Reading nested local `JSON` files, live JSON endpoints, and querying `MySQL` via `read_sql_query()`
- [x] Building paginated REST API harvesters with `.env` secret management
- [x] Scraping multi-page HTML listings with `BeautifulSoup` (`lxml`) and custom request headers

</details>

<details open>
<summary><b>Phase 2 — EDA & Data Cleaning (Completed)</b></summary>

- [x] Running the 7-step structural dataset audit (`shape`, `sample`, `info`, `isnull`, `describe`, `duplicated`, `corr`)
- [x] Removing index-export artifacts (`Unnamed: 0`) and inspecting column bounds
- [x] Visualizing univariate categorical (`countplot`, `pie`) and numerical (`histplot`, `displot` + KDE, `boxplot`) distributions
- [x] Analyzing bi-/multivariate relationships (`scatterplot`, `barplot`, `lineplot`, `pairplot`, `crosstab` + `heatmap`/`clustermap`)
- [x] Generating automated interactive HTML EDA reports via `ydata_profiling`

</details>

<details>
<summary><b>Phase 3 — Feature Engineering (In Progress)</b></summary>

- [ ] Missing value imputation strategies (simple, KNN, iterative)
- [ ] Feature scaling (`StandardScaler`, `MinMaxScaler`, `RobustScaler`)
- [ ] Categorical encoding (`OneHotEncoder`, `OrdinalEncoder`)
- [ ] Mathematical & distribution transformations (log, Box-Cox, Yeo-Johnson, binning)
- [ ] Composable preprocessing with `scikit-learn` `ColumnTransformer` and `Pipeline`

</details>
