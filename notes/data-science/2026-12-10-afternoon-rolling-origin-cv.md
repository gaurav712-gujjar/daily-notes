# Rolling Origin CV

**Category:** Data Science  
**Date:** 2026-12-10 (afternoon)

---

# Rolling Origin Cross‑Validation

Rolling Origin (also called **time‑series split** or **forward‑chaining**) is a validation strategy tailored for sequential data.  
Instead of randomly shuffling observations, the data are split chronologically: each fold trains on an expanding window of past records and validates on the next contiguous block. This respects temporal order, preventing leakage from future information into the training set.

**When to use it**  
- Forecasting problems (sales, demand, stock prices) where the model must predict future values.  
- Situations with concept drift, allowing you to assess how performance evolves as more recent data become available.  
- Model selection for algorithms that assume independent and identically distributed samples, which is violated in time‑series contexts.

**Key properties**

| Property | Typical setting |
|----------|-----------------|
| Training window | Expands with each fold (e.g., first 12 months, then 13 months, …) |
| Validation size   | Fixed (e.g., next 1 month) or growing |
| Number of folds   | Determined by total horizon and validation length |

**Python example (scikit‑learn)**

```python
import pandas as pd
from sklearn.model_selection import TimeSeriesSplit
from sklearn.ensemble import GradientBoostingRegressor
from sklearn.metrics import mean_absolute_error

# dummy time‑indexed data
df = pd.read_csv('sales.csv', parse_dates=['date']).set_index('date')
X, y = df.drop(columns='sales'), df['sales']

tscv = TimeSeriesSplit(n_splits=5, test_size=30)   # 30‑day validation blocks
mae_scores = []

for train_idx, test_idx in tscv.split(X):
    X_train, X_test = X.iloc[train_idx], X.iloc[test_idx]
    y_train, y_test = y.iloc[train_idx], y.iloc[test_idx]

    model = GradientBoostingRegressor()
    model.fit(X_train, y_train)
    preds = model.predict(X_test)
    mae_scores.append(mean_absolute_error(y_test, preds))

print('Avg MAE:', sum(mae_scores) / len(mae_scores))
```

The rolling origin scheme yields a realistic estimate of how the model will behave when deployed on future, unseen timestamps.
