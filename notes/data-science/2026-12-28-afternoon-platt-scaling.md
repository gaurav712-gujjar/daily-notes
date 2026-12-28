# Platt Scaling

**Category:** Data Science  
**Date:** 2026-12-28 (afternoon)

---

# Platt Scaling for Model Calibration

**What it is**  
Platt scaling is a post‑processing method that converts the raw scores (logits) of a binary classifier into well‑calibrated probability estimates. It fits a sigmoid \(p = \frac{1}{1+e^{(Az+B)}}\) to a validation set, where \(z\) are the original model outputs and \(A, B\) are learned via maximum‑likelihood logistic regression.

**Why/where it’s used**  
Many classifiers (e.g., SVMs, tree ensembles) output scores that are not true probabilities, which hurts downstream tasks like risk assessment, decision thresholds, or ensemble voting. Platt scaling is lightweight, works with any scoring model, and is especially handy when you need reliable probability estimates but cannot retrain the original model.

**Quick example (scikit‑learn)**  

```python
from sklearn import svm, datasets
from sklearn.model_selection import train_test_split
from sklearn.calibration import CalibratedClassifierCV
import numpy as np

X, y = datasets.load_breast_cancer(return_X_y=True)
X_train, X_val, y_train, y_val = train_test_split(X, y, test_size=0.2, random_state=42)

# Train an SVM that returns decision function values
base_clf = svm.SVC(kernel='rbf', probability=False)
base_clf.fit(X_train, y_train)

# Apply Platt scaling using CalibratedClassifierCV (method='sigmoid')
platt = CalibratedClassifierCV(base_clf, method='sigmoid', cv='prefit')
platt.fit(X_val, y_val)

# Calibrated probabilities
probs = platt.predict_proba(X_val)[:, 1]
print("Brier score (calibrated):", np.mean((probs - y_val) ** 2))
```

The `CalibratedClassifierCV` wrapper fits the sigmoid parameters on a held‑out set, yielding probabilities that align closely with observed frequencies.

---
