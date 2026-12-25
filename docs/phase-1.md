# Phase 1: Data Gathering & Ingestion

**Status:** Completed · **Notebooks:** 4 · **Data Files:** 9

[Home](../README.md) · **Phase 1** · [Phase 2](phase-2.md) · [Phase 3](phase-3.md) · [Quick Reference](cheat-sheet.md)

---

## Notebooks

| Directory / Notebook | Dataset / Output | What It Does |
| :--- | :--- | :--- |
| [`CSV/working_with_csv.ipynb`](../CSV/working_with_csv.ipynb) | 6 datasets (up to 19,158 rows) | Reads local and remote CSV/TSV files, handling custom delimiters, `latin-1` encoding, header offsets, chunking, date parsing, and converters. |
| [`JSON & SQL/working_with_json_and_sql.ipynb`](../JSON%20%26%20SQL/working_with_json_and_sql.ipynb) | [`train.json`](../JSON%20%26%20SQL/train.json) (39,774 rows) | Loads nested JSON files and live JSON endpoints, and queries a local MySQL database via `read_sql_query()`. |
| [`Fetching from API/API.ipynb`](../Fetching%20from%20API/API.ipynb) | [`cric_ply.csv`](../Fetching%20from%20API/cric_ply.csv) (1,525 × 3) | Fetches paginated records across 60 API offsets using `.env` credentials and merges them into one CSV. |
| [`WebScraping/webscrap.ipynb`](../WebScraping/webscrap.ipynb) | [`companies_info.csv`](../WebScraping/companies_info.csv) (40 × 8) | Scrapes company records across 10 pages with `BeautifulSoup`, custom headers, and fault-tolerant parsing. |

---

## CSV Datasets Reference

| File | Rows × Cols | Primary Technique |
| :--- | :---: | :--- |
| [`aug_train.csv`](../CSV/aug_train.csv) | 19,158 × 14 | `index_col`, `usecols`, `dtype`, `na_values`, `chunksize` |
| [`IPL Matches 2008-2020.csv`](../CSV/IPL%20Matches%202008-2020.csv) | 816 × 17 | `parse_dates`, `converters` |
| [`movie_titles_metadata.tsv`](../CSV/movie_titles_metadata.tsv) | 617 × 6 | `sep='\t'`, explicit `names=[...]` |
| [`zomato.csv`](../CSV/zomato.csv) | 9,551 × 21 | `encoding='latin-1'` |
| [`student_placement.csv`](../CSV/student_placement.csv) | 500 × 4 | Baseline tabular ingestion |
| [`test.csv`](../CSV/test.csv) | 5 × 15 | `header=1` offset correction |

---

## `pd.read_csv()` Parameter Reference

| Technique | Parameter | Purpose |
| :--- | :--- | :--- |
| Remote Loading | `requests` + `StringIO` | Streams CSV text directly from web URLs into memory |
| Custom Delimiters | `sep='\t'`, `names=[...]` | Parses TSVs and assigns missing header names |
| Index & Header Shift | `index_col`, `header=1`, `nrows` | Promotes an ID column to index and skips metadata/blank rows |
| Memory & Types | `usecols`, `dtype`, `chunksize=5000` | Filters columns, downcasts types, and streams large files in batches |
| Encoding & Bad Lines | `encoding='latin-1'`, `error_bad_lines=False` | Prevents decode errors and skips malformed rows (`on_bad_lines='skip'` in modern Pandas) |
| Dates, Nulls & Transforms | `parse_dates`, `na_values`, `converters` | Parses `datetime64`, maps placeholder strings to `NaN`, cleans values on read |

---

## Skills Checklist (7/7)

- [x] Loading local and remote delimited files (`CSV`, `TSV`) with custom delimiters and header alignment
- [x] Resolving character encoding errors (`latin-1`) and skipping malformed rows
- [x] Optimizing ingestion memory via `usecols`, `dtype`, and `chunksize`
- [x] Parsing dates and applying in-flight `converters` and custom `na_values`
- [x] Reading nested local `JSON` files, live JSON endpoints, and querying `MySQL` via `read_sql_query()`
- [x] Building paginated REST API harvesters with `.env` secret management
- [x] Scraping multi-page HTML listings with `BeautifulSoup` (`lxml`) and custom request headers
