# L1 Regularization

**Category:** AI/ML Concepts  
**Date:** 2026-12-05 (afternoon)

---

# L1 Regularization (Lasso)

L1 regularization adds the absolute value of the model coefficients to the loss function:  

\[
\mathcal{L}_{\text{total}} = \mathcal{L}_{\text{empirical}} + \lambda \sum_{j}|w_j|
\]

Because the penalty is linear, many coefficients are driven exactly to zero during optimization. This sparsity makes L1 useful for **feature selection** and for building interpretable models, especially when the number of predictors exceeds the number of observations.

**Practical uses**
- High‑dimensional data (e.g., genomics, text) where only a subset of features is informative.  
- Reducing model storage/computation in embedded systems.  
- Preventing over‑fitting when many correlated variables exist (L1 tends to pick one from a group).

**Example (scikit‑learn)**  

```python
from sklearn.linear_model import Lasso
from sklearn.datasets import make_regression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error

# Synthetic high‑dimensional data
X, y = make_regression(n_samples=200, n_features=1000,
                       n_informative=10, noise=0.5, random_state=42)

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=1)

# Lasso with strong regularization
lasso = Lasso(alpha=0.1, max_iter=5000)
lasso.fit(X_train, y_train)

print("Non‑zero coefficients:", (lasso.coef_ != 0).sum())
print("Test RMSE:", mean_squared_error(y_test, lasso.predict(X_test), squared=False))
```

In this snippet, `alpha` controls the strength of the L1 penalty. After fitting, only a few of the 1000 features retain non‑zero weights, demonstrating automatic feature selection.

---
