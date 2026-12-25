# Quick Reference

**Scope:** Phases 1–3

[Home](../README.md) · [Phase 1](phase-1.md) · [Phase 2](phase-2.md) · [Phase 3](phase-3.md) · **Quick Reference**

---

## 1. Plot Selection

| Scenario | Plot(s) | Purpose |
| :--- | :--- | :--- |
| 1 Categorical | `sns.countplot()`, `plt.pie(autopct=...)` | Counts and percentage shares |
| 1 Numerical | `sns.displot(kde=True)`, `sns.boxplot()` | Distribution, median, IQR, outliers |
| Num × Num | `sns.scatterplot(hue, style)`, `sns.pairplot()` | Correlations, clusters, pairwise separability |
| Num × Cat | `sns.barplot()`, `sns.boxplot()`, `sns.lineplot()` | Group means, spread, ordered time trends |
| Cat × Cat / Matrix | `pd.crosstab()` → `heatmap` / `clustermap` | Frequencies and hierarchical similarity |

## 2. Models & Feature Scaling

| Require Scaling | Scale-Invariant |
| :--- | :--- |
| Linear / Logistic Regression | Decision Tree |
| K-Nearest Neighbors (KNN) | Random Forest |
| Support Vector Machines (SVM) | Gradient Boosting / XGBoost / LightGBM |
| K-Means / Hierarchical Clustering | Naive Bayes |
| PCA & Neural Networks | |

## 3. Scaler Selection

| Situation | Choice |
| :--- | :--- |
| Gaussian-like data | `StandardScaler` |
| Bounded `[0, 1]` range | `MinMaxScaler` |
| Strong outliers present | `RobustScaler` |
| Sparse matrix (mostly zeros) | `MaxAbsScaler` |
| Centered bounded range `[-1, 1]` | Mean Normalization |

## 4. Categorical Encoder Selection

| Feature Type | Encoder | Note |
| :--- | :--- | :--- |
| Ordinal (`Low < Med < High`) | `OrdinalEncoder` | Explicitly specify `categories=[...]` |
| Nominal (`Delhi`, `Mumbai`) | `OneHotEncoder` | `drop='first'` for linear models |
| Target (`y`) | `LabelEncoder` | Use for `y` only |
| High-cardinality nominal | Target / Frequency / Binary | Avoids curse of dimensionality |

## 5. Data Leakage Rule

```text
Raw Data ──► train_test_split() ──► fit(X_train) ──► transform(X_train) & transform(X_test)
```
