# Phase 3: Feature Engineering

**Status:** In Progress (Categorical Encoding) · **Notebooks:** 2 · **Checklist:** 2/8

[Home](../README.md) · [Phase 1](phase-1.md) · [Phase 2](phase-2.md) · **Phase 3** · [Quick Reference](cheat-sheet.md)

---

> **Data Leakage Rule:** Split first (`train_test_split`), fit transformers on `X_train` only, then apply `transform()` to both `X_train` and `X_test`.

## 1. Feature Scaling — Numerical Data (Completed)

| Family | Method | Class | Formula | Range / Property | Use Case |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Standardization** | Z-Score Scaling | `StandardScaler` | $x' = \frac{x - \mu}{\sigma}$ | Mean `0`, Std `1` | Gaussian-like data, LogReg, SVM, KNN, PCA |
| **Normalization** | Min-Max Scaling | `MinMaxScaler` | $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$ | Bounded `[0, 1]` | Known bounds, images, Neural Nets |
| **Normalization** | Mean Normalization | *Manual* | $x' = \frac{x - \mu}{x_{\max} - x_{\min}}$ | Centered `[-1, 1]` | Centered bounded features |
| **Normalization** | Max Absolute Scaling | `MaxAbsScaler` | $x' = \frac{x}{\lvert x_{\max} \rvert}$ | `[-1, 1]`, keeps `0` | Sparse matrices (TF-IDF, BoW) |
| **Normalization** | Robust Scaling | `RobustScaler` | $x' = \frac{x - \text{median}}{\text{IQR}}$ | Median `0`, IQR `1` | Datasets with strong outliers |

### Notebooks

| Directory / Notebook | Dataset | What It Does |
| :--- | :--- | :--- |
| [`Feature Engineering/Standardization/standardization.ipynb`](../Feature%20Engineering/Standardization/standardization.ipynb) | [`Social_Network_Ads.csv`](../Feature%20Engineering/Standardization/Social_Network_Ads.csv) (400 rows) | Applies `StandardScaler` after a 90/10 split and compares before vs. after scatter and KDE plots. |
| [`Standardization/std.ipynb`](../Standardization/std.ipynb) | [`Social_Network_Ads.csv`](../Standardization/Social_Network_Ads.csv) (400 rows) | Extended analysis showing `LogisticRegression` gain (`0.658 → 0.867`), unchanged `DecisionTreeClassifier` (`0.875`), and outlier effects. |
| `Feature Engineering/Normalization/` | — | No implementation file; all four normalization methods are documented above. |

---

## 2. Categorical Encoding — Categorical Data (In Progress)

| Data Type | Encoder | Example | Note |
| :--- | :--- | :--- | :--- |
| **Ordinal** (ordered) | `OrdinalEncoder` | `Low < Medium < High → 0, 1, 2` | Explicitly specify `categories` order. |
| **Nominal** (unordered) | `OneHotEncoder` | `City → binary columns` | Use `drop='first'` for linear models to avoid multicollinearity. |
| **Target (`y`)** | `LabelEncoder` | `No / Yes → 0, 1` | Use only for the target column `y`. |

### High-Cardinality Encoding (Planned)

- **Target / Mean Encoding:** Replaces categories with target mean (use out-of-fold / smoothing to prevent leakage).
- **Frequency / Count Encoding:** Replaces categories with training-set frequency.
- **Binary Encoding:** Encodes integers as binary digits across fewer columns.
- **Rare-Category Grouping:** Buckets infrequent categories into `"Other"` before One-Hot Encoding.

---

## 3. Planned Topics

| Topic | Techniques | Purpose |
| :--- | :--- | :--- |
| Missing Value Imputation | `SimpleImputer`, `KNNImputer`, `IterativeImputer` | Handles missing values without dropping rows |
| Outlier Handling | Z-score, IQR capping/trimming, Winsorization | Reduces distortion in linear and distance-based models |
| Distribution Transforms | Log, Reciprocal, Sqrt, Box-Cox, Yeo-Johnson, Binning | Reduces skewness and captures non-linear ranges |
| Feature Construction & Selection | Ratios, variance threshold, correlation/mutual info | Adds predictive signal and removes redundant features |
| Pipelines | `ColumnTransformer`, `Pipeline` | Ensures reproducible, leakage-free preprocessing |

---

## Skills Checklist (2/8)

- [x] Standardization (`StandardScaler`) — implementation, distribution plots, model accuracy & outlier analysis
- [x] Normalization concepts — all 4 general types (`MinMaxScaler`, Mean Normalization, `MaxAbsScaler`, `RobustScaler`)
- [ ] Categorical encoding *(current)* — `OrdinalEncoder`, `OneHotEncoder`, `LabelEncoder`, dummy variable trap
- [ ] High-cardinality encoding — Target/Mean, Frequency, Binary encoding
- [ ] Missing value imputation strategies (`SimpleImputer`, `KNNImputer`, `IterativeImputer`)
- [ ] Outlier detection & handling (IQR, Z-score, Winsorization)
- [ ] Mathematical & distribution transforms (log, reciprocal, Box-Cox, Yeo-Johnson, binning)
- [ ] Composable preprocessing with `scikit-learn` `ColumnTransformer` and `Pipeline`
