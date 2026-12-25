<div align="center">

# Phase 3 · Feature Engineering

![Status](https://img.shields.io/badge/Status-In_Progress_(Encoding)-2979FF?style=flat-square)
![Notebooks](https://img.shields.io/badge/Notebooks-2-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Progress](https://img.shields.io/badge/Checklist-2%2F8-00C853?style=flat-square)

[← Home](../README.md) · [← Phase 1](phase-1.md) · [← Phase 2](phase-2.md) · **Phase 3** · [Cheat Sheet →](cheat-sheet.md)

</div>

---

Transforming raw features into model-ready inputs. Feature Transformation starts with **Feature Scaling** (numerical data) and **Categorical Encoding** (categorical data), expanding into deeper preprocessing techniques.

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

## 1. Feature Scaling — Numerical Data (Completed)

Puts numerical features on a comparable scale so large-magnitude features (e.g., `EstimatedSalary: 15,000–150,000`) do not dominate smaller features (e.g., `Age: 18–60`).

> **Golden Rule (Avoid Data Leakage):** Split **first**, call `scaler.fit(X_train)` on the **training set only**, and call `transform()` on both `X_train` and `X_test`.

### Standardization vs. Normalization (All 4 Types)

| Family | Method | Scikit-learn Class | Formula | Output / Property | Best Used When |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Standardization** | **Z-Score Scaling** | `StandardScaler` | $x' = \frac{x - \mu}{\sigma}$ | Mean = `0`, Std = `1` (unbounded) | Normal-like data, Logistic/Linear Regression, SVM, KNN, PCA, Neural Nets |
| **Normalization** | **Min-Max Scaling** *(most popular)* | `MinMaxScaler` | $x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}$ | Bounded `[0, 1]` | Exact min/max known (e.g., image pixels, Neural Nets); sensitive to outliers |
| **Normalization** | **Mean Normalization** | *(manual / custom)* | $x' = \frac{x - \mu}{x_{\max} - x_{\min}}$ | Centered around `0`, within `[-1, 1]` | When centered bounded features are desired |
| **Normalization** | **Max Absolute Scaling** | `MaxAbsScaler` | $x' = \frac{x}{\lvert x_{\max} \rvert}$ | Bounded `[-1, 1]`, keeps zeros `0` | Sparse datasets (e.g., TF-IDF, bag-of-words) |
| **Normalization** | **Robust Scaling** | `RobustScaler` | $x' = \frac{x - \text{median}}{\text{IQR}}$ | Median = `0`, IQR = `1` | Datasets with **strong outliers** |

> **Note on `normalization.ipynb`:** Min-Max scaling is mathematically straightforward to apply, so I focused coding time on Standardization's behavior, distribution plots, accuracy impact, and outlier effect — while documenting all 4 Normalization types above for revision.

### Implemented Notebooks & Key Findings

| Notebook | Dataset | What It Covers |
| :--- | :--- | :--- |
| [`Feature Engineering/Standardization/standardization.ipynb`](../Feature%20Engineering/Standardization/standardization.ipynb) | [`Social_Network_Ads.csv`](../Feature%20Engineering/Standardization/Social_Network_Ads.csv) (400 rows) | `train_test_split`, `StandardScaler` (`fit`/`transform`), before vs. after scatter & KDE plots |
| [`Standardization/std.ipynb`](../Standardization/std.ipynb) | [`Social_Network_Ads.csv`](../Standardization/Social_Network_Ads.csv) (400 rows) | Extended comparison: `scaler.mean_`, `.describe()` check (`mean=0, std=1`), **model accuracy impact**, and **effect of outliers** |
| `Feature Engineering/Normalization/` | — | Empty folder (concepts & 4 formulas documented above) |

**Observed Model Impact (`std.ipynb`):**
- **`LogisticRegression`:** `0.658` → **`0.867`** (+20.8% accuracy after `StandardScaler`)
- **`DecisionTreeClassifier`:** `0.875` → `0.875` (unchanged — tree splits are scale-invariant)
- **Outlier Effect:** Extreme points (`Age: 5, 90, 95`, `Salary: 1000, 250000, 350000`) visibly pull `StandardScaler` mean/std; shape stays preserved, outliers remain outliers.

---

## 2. Categorical Encoding — Categorical Data (Currently Learning)

Converts categorical text labels into numerical inputs based on whether **order matters**.

| Data Type | Meaning | Encoding Method | Scikit-learn / Pandas | Example | Key Caveat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Ordinal** | Categories have a **meaningful rank / order** | **Ordinal Encoding** | `OrdinalEncoder(categories=[...])` | `Low < Medium < High` → `0, 1, 2` | Explicitly pass `categories` order; don't rely on alphabetical sorting |
| **Nominal** | Categories have **no inherent order** | **One-Hot Encoding** | `OneHotEncoder()` / `pd.get_dummies()` | `City: {Delhi, Mumbai, Pune}` → binary cols | Use `drop='first'` for linear models to avoid the **dummy variable trap** (multicollinearity) |
| **Target (`y`)** | Output class labels (classification) | **Label Encoding** | `LabelEncoder()` | `Purchased: {No, Yes}` → `0, 1` | Use **only** for the target column `y`, not nominal input features `X` |

### High-Cardinality Encoding (Planned)

- **Target / Mean Encoding:** Replaces each category with the mean of target `y` *(use out-of-fold / smoothing to avoid leakage)*.
- **Frequency / Count Encoding:** Replaces each category with its training-set frequency.
- **Binary Encoding:** Encodes category integers as binary digits across $\lceil \log_2(k) \rceil$ columns instead of $k$.
- **Rare-Category Grouping:** Buckets infrequent categories into `"Other"` before One-Hot Encoding.

---

## 3. Upcoming in Phase 3 (Planned)

| Topic | Techniques to Cover | Why It Matters |
| :--- | :--- | :--- |
| **Missing Value Imputation** | `SimpleImputer`, `KNNImputer`, `IterativeImputer`, missing indicators | Handles `NaN` values cleanly without dropping valuable rows |
| **Outlier Handling** | Z-score method, IQR capping/trimming, percentile Winsorization | Reduces distortion in linear/distance-based models |
| **Function & Power Transforms** | Log, Reciprocal, Square Root, **Box-Cox** (`> 0`), **Yeo-Johnson** (any real) | Makes skewed numerical distributions closer to Gaussian |
| **Discretization / Binning** | Uniform, quantile, k-means binning (`KBinsDiscretizer`) | Captures non-linear effects and groups continuous ranges |
| **Feature Construction & Selection** | Domain ratios/interactions, variance threshold, correlation/mutual info | Adds predictive signal and removes noisy/redundant features |
| **Preprocessing Pipelines** | `ColumnTransformer`, `Pipeline`, `make_pipeline` | Keeps transformations reproducible, clean, and leakage-free |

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

---

<div align="center">

[← Phase 2: EDA](phase-2.md) · [Home](../README.md) · [Quick Revision Cheat Sheet →](cheat-sheet.md)

</div>
