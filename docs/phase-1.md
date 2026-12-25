<div align="center">

# Phase 1 · Data Gathering & Ingestion

![Status](https://img.shields.io/badge/Status-Completed-00C853?style=flat-square)
![Notebooks](https://img.shields.io/badge/Notebooks-4-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Data_Files](https://img.shields.io/badge/Data_Files-9-3776AB?style=flat-square&logo=pandas&logoColor=white)

[← Home](../README.md) · **Phase 1** · [Phase 2: EDA →](phase-2.md) · [Phase 3: Feature Eng. →](phase-3.md) · [Cheat Sheet](cheat-sheet.md)

</div>

---

Extracting real-world data across flat files, semi-structured payloads, relational databases, paginated APIs, and live web pages into clean Pandas DataFrames.

## Modules Overview

| Module | Notebook | Data / Output | Core Techniques |
| :--- | :--- | :--- | :--- |
| **Delimited Files** | [`CSV/working_with_csv.ipynb`](../CSV/working_with_csv.ipynb) | 6 datasets (`19k+` rows max) | Custom delimiters, encoding fixes, chunked reading, `parse_dates`, `converters` |
| **JSON & Relational DB** | [`JSON & SQL/working_with_json_and_sql.ipynb`](../JSON%20%26%20SQL/working_with_json_and_sql.ipynb) | [`train.json`](../JSON%20%26%20SQL/train.json) (39,774 recipes) | Nested JSON loading, live API JSON, MySQL queries via `read_sql_query()` |
| **REST APIs** | [`Fetching from API/API.ipynb`](../Fetching%20from%20API/API.ipynb) | [`cric_ply.csv`](../Fetching%20from%20API/cric_ply.csv) (1,525 × 3) | `.env` secret management, 60-page offset pagination, batch `pd.concat()` |
| **Web Scraping** | [`WebScraping/webscrap.ipynb`](../WebScraping/webscrap.ipynb) | [`companies_info.csv`](../WebScraping/companies_info.csv) (40 × 8) | Browser headers, `BeautifulSoup` + `lxml`, CSS selectors, fault-tolerant parsing |

---

## CSV Datasets Reference

| File | Rows × Cols | Purpose in Learning |
| :--- | :---: | :--- |
| [`aug_train.csv`](../CSV/aug_train.csv) | 19,158 × 14 | HR analytics for `index_col`, `usecols`, `dtype` downcasting, `na_values`, and `chunksize` |
| [`IPL Matches 2008-2020.csv`](../CSV/IPL%20Matches%202008-2020.csv) | 816 × 17 | Match logs for `parse_dates` and in-flight value standardization via `converters` |
| [`movie_titles_metadata.tsv`](../CSV/movie_titles_metadata.tsv) | 617 × 6 | Headerless TSV for `sep='\t'` and explicit column naming (`names=[...]`) |
| [`zomato.csv`](../CSV/zomato.csv) | 9,551 × 21 | Non-UTF-8 restaurant records resolving `UnicodeDecodeError` with `encoding='latin-1'` |
| [`student_placement.csv`](../CSV/student_placement.csv) | 500 × 4 | Compact tabular dataset (IQ, CGPA, placement) for baseline ingestion checks |
| [`test.csv`](../CSV/test.csv) | 5 × 15 | Leading blank offset row handled with `header=1` |

## `pd.read_csv()` Quick Parameter Reference

| Technique | Parameter | What It Solves |
| :--- | :--- | :--- |
| **Remote Loading** | `requests` + `StringIO` | Streams CSV text directly from web URLs into memory |
| **Custom Delimiters** | `sep='\t'`, `names=[...]` | Parses TSVs and assigns missing header names |
| **Index & Header Shift** | `index_col`, `header=1`, `nrows` | Promotes an ID column to index and skips metadata/blank leading lines |
| **Memory & Types** | `usecols`, `dtype`, `chunksize=5000` | Filters columns, downcasts types, and streams large files in batches |
| **Encoding & Bad Lines** | `encoding='latin-1'`, `error_bad_lines=False` | Prevents decode crashes and skips malformed delimiter rows *(modern Pandas: `on_bad_lines='skip'`)* |
| **Dates, Nulls & Transforms** | `parse_dates`, `na_values`, `converters` | Parses `datetime64`, maps placeholder strings to `NaN`, and cleans values on read |

---

## Ingestion Pipelines

### 1. JSON & SQL (`working_with_json_and_sql.ipynb`)
- Loads nested ingredient arrays from [`train.json`](../JSON%20%26%20SQL/train.json) and live currency exchange payloads via `pd.read_json()`.
- Connects to a local MySQL `world` database using `mysql.connector` and executes SQL directly into DataFrames via `pd.read_sql_query()`.

### 2. Paginated REST API (`API.ipynb`)
```text
.env (CRICAPI_KEY) ──► python-dotenv ──► Loop offset 0..59 ──► JSON['data'] ──► pd.concat() ──► cric_ply.csv
```
- Keeps credentials outside source code, iterates across 60 offset requests, strips redundant ID columns, and exports merged records.

### 3. Web Scraping (`webscrap.ipynb`)
```text
AmbitionBox Pages 1..10 (custom User-Agent) ──► BeautifulSoup (lxml) ──► CSS / div.mb-5 parsing ──► companies_info.csv
```
- Mimics browser headers (`User-Agent`, `Accept`, `Accept-Language`) to avoid access blocks.
- Extracts company `name`, `industry & locations`, `rating`, `reviews`, `salaries`, `interviews`, and `jobs` with `try/except AttributeError` guards and `.strip()` normalization.

---

## Skills Checklist (7/7)

- [x] Loading local and remote delimited files (`CSV`, `TSV`) with custom delimiters and header alignment
- [x] Resolving character encoding errors (`latin-1`) and skipping malformed rows
- [x] Optimizing ingestion memory via `usecols`, `dtype`, and `chunksize`
- [x] Parsing dates and applying in-flight `converters` and custom `na_values`
- [x] Reading nested local `JSON` files, live JSON endpoints, and querying `MySQL` via `read_sql_query()`
- [x] Building paginated REST API harvesters with `.env` secret management
- [x] Scraping multi-page HTML listings with `BeautifulSoup` (`lxml`) and custom request headers

---

<div align="center">

[← Back to Home](../README.md) · [Next: Phase 2 — EDA & Cleaning →](phase-2.md)

</div>
