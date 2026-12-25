<div align="center">

# 30-Second Quick Revision Cheat Sheet

![Scope](https://img.shields.io/badge/Scope-Phases_1_→_3-2979FF?style=flat-square)
![Purpose](https://img.shields.io/badge/Purpose-Rapid_Revision-00C853?style=flat-square)

[← Home](../README.md) · [Phase 1](phase-1.md) · [Phase 2](phase-2.md) · [Phase 3](phase-3.md) · **Cheat Sheet**

</div>

---

## 1. Which Plot Should I Pick?

| Scenario | Best Plot(s) | What It Shows |
| :--- | :--- | :--- |
| **1 Categorical** | `sns.countplot()` · `plt.pie(autopct=...)` | Exact class counts & percentage share |
| **1 Numerical** | `sns.displot(kde=True)` · `sns.boxplot()` | Shape/skewness, density, median, IQR & outliers |
| **Num × Num** | `sns.scatterplot(hue, style)` · `sns.pairplot()` | Correlations, clusters & pairwise separability |
| **Num × Cat** | `sns.barplot()` · `sns.boxplot()` · `sns.lineplot()` | Group means, spread, or ordered time trends |
| **Cat × Cat / Matrix** | `pd.crosstab()` → `heatmap` / `clustermap` | Frequencies & hierarchical similarity |

## 2. Which Models Need Feature Scaling?

| Need Scaling | Don't Need Scaling |
| :--- | :--- |
| Linear / Logistic Regression | Decision Tree |
| K-Nearest Neighbors (KNN) | Random Forest |
| Support Vector Machines (SVM) | Gradient Boosting / XGBoost / LightGBM |
| K-Means / Hierarchical Clustering | Naive Bayes |
| PCA & Neural Networks | |

## 3. Standardization vs. Normalization

| Situation | Go-To Scaler |
| :--- | :--- |
| Unsure / roughly Gaussian data | `StandardScaler` |
| Need exact `[0, 1]` bounds | `MinMaxScaler` |
| Strong outliers in data | `RobustScaler` |
| Sparse matrix (mostly zeros) | `MaxAbsScaler` |
| Need centered bounded range `[-1, 1]` | Mean Normalization |

## 4. Which Categorical Encoder?

| Feature Type | Encoder | Important Note |
| :--- | :--- | :--- |
| **Ordinal** (`Low < Med < High`) | `OrdinalEncoder` | Explicitly set `categories=[...]` |
| **Nominal** (`Delhi`, `Mumbai`) | `OneHotEncoder` | `drop='first'` for linear models (dummy variable trap) |
| **Target (`y`)** | `LabelEncoder` | Never use for nominal input features `X` |
| **High-cardinality nominal** | Target / Frequency / Binary | Prevents curse of dimensionality |

## 5. The Data Leakage Golden Rule

```text
Raw Data ──► train_test_split() ──► fit(X_train) ──► transform(X_train) & transform(X_test)
```

Never fit a scaler, imputer, or encoder on the full dataset before splitting.

---

<div align="center">

[← Phase 3: Feature Engineering](phase-3.md) · [Back to Home](../README.md)

</div>
