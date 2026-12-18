# Target Encoding for Categorical Variables

**Category:** Data Science  
**Date:** 2026-12-18 (morning)

---

# Target Encoding for Categorical Variables

Target encoding (also called mean encoding) replaces each category with a summary statistic of the target variable—typically the conditional mean \(E[y \mid X = \text{category}]\).  
For a binary classification problem this becomes the proportion of positive examples in each category; for regression it is the average target value.

**Why use it?**  
- **Low cardinality, high predictive power:** When a categorical feature has many levels but each level carries distinct information about the outcome, one‑hot encoding creates a huge sparse matrix, while target encoding yields a dense numeric column.  
- **Model‑agnostic:** Works well with linear models, tree‑based ensembles, and neural nets.  
- **Regularization needed:** To avoid over‑fitting on rare categories, smoothing (blending global mean with category mean) and cross‑validated encoding are common.

**Typical workflow**

1. Split data into folds.  
2. For each fold, compute the encoding on the *training* portion only.  
3. Apply the mapping to the *validation* portion.  
4. Concatenate all folds to obtain a fully encoded column.

```python
import pandas as pd
import category_encoders as ce
from sklearn.model_selection import KFold

X = pd.DataFrame({'city': ['NY','LA','NY','SF','LA','SF','NY']})
y = pd.Series([1,0,1,0,0,1,1])

kf = KFold(n_splits=3, shuffle=True, random_state=42)
enc = ce.TargetEncoder(cols=['city'], smoothing=10)

X_enc = pd.Series(index=X.index, dtype=float)
for tr_idx, val_idx in kf.split(X):
    enc.fit(X.iloc[tr_idx], y.iloc[tr_idx])
    X_enc.iloc[val_idx] = enc.transform(X.iloc[val_idx])['city']

print(X_enc)
```

The output is a single numeric column where each city is replaced by a smoothed estimate of the probability of the positive class, ready for any downstream model.
