# Stratified Group K-Fold

**Category:** Machine Learning  
**Date:** 2026-12-19 (afternoon)

---

# Stratified Group K-Fold Cross-Validation

**What it is**  
Stratified Group K-Fold (SGKF) is a cross‑validation splitter that simultaneously respects two constraints:  
1. **Stratification** – each fold preserves the overall class distribution of the target variable.  
2. **Group integrity** – all samples belonging to the same group (e.g., a patient, a user, or a time series segment) are kept together in a single fold, preventing data leakage.

**When to use**  
- **Medical data** where multiple measurements come from the same patient.  
- **Recommendation systems** where interactions are grouped by user.  
- **Time‑series windows** grouped by device or location.  
SGKF ensures that performance estimates are realistic (no “future” information leaks) while still giving balanced class representation for metrics such as AUC or F1.

**Python example (scikit‑learn 1.4+)**

```python
from sklearn.model_selection import StratifiedGroupKFold
import numpy as np

X = np.random.randn(100, 5)               # features
y = np.random.choice([0, 1], size=100)    # binary target
groups = np.repeat(np.arange(20), 5)      # 20 groups, 5 samples each

sgkf = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)

for fold, (train_idx, test_idx) in enumerate(sgkf.split(X, y, groups)):
    print(f"Fold {fold+1}")
    print("  Train class balance:", np.bincount(y[train_idx]))
    print("  Test class balance :", np.bincount(y[test_idx]))
    print("  Groups in test:", np.unique(groups[test_idx]))
```

The loop prints balanced class counts per fold and confirms that no group appears in both train and test sets.

**Key take‑away**  
Stratified Group K-Fold is the go‑to splitter whenever you need *both* class balance and strict group separation, delivering trustworthy validation scores for models trained on clustered or longitudinal data.
