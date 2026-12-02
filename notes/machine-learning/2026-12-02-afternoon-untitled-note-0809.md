# Untitled Note - 0809

**Category:** Machine Learning  
**Date:** 2026-12-02 (afternoon)

---

# Platt Scaling for Probability Calibration

**Concept**  
Platt Scaling is a post‑processing technique that transforms the raw scores (logits) of a binary classifier into well‑calibrated probability estimates. It fits a sigmoid \(P(y=1|s)=\frac{1}{1+\exp(As+B)}\) to the validation set, where *s* are the classifier’s scores and *A*, *B* are learned via maximum likelihood (usually with a simple logistic regression).

**When & Why to Use It**  
- **Imbalanced domains** (e.g., medical diagnosis) where reliable probabilities guide decisions.  
- **Ensemble stacking** where downstream models require calibrated inputs.  
- **Risk‑aware systems** (credit scoring, fraud detection) that need true likelihoods rather than just ranking.  
Platt Scaling works best when the underlying model already has decent discrimination (high AUC) but its raw scores are poorly aligned with observed frequencies.

**Quick Example (scikit‑learn)**  

```python
import numpy as np
from sklearn import svm, datasets
from sklearn.model_selection import train_test_split
from sklearn.calibration import CalibratedClassifierCV, calibration_curve
import matplotlib.pyplot as plt

# Load data and split
X, y = datasets.make_classification(n_samples=2000, n_features=20,
                                    n_informative=15, random_state=42)
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3,
                                                    stratify=y, random_state=1)

# Base SVM (outputs raw decision function)
base_clf = svm.SVC(kernel='rbf', probability=False)   # no built‑in probs
base_clf.fit(X_train, y_train)

# Apply Platt scaling via CalibratedClassifierCV (method='sigmoid')
platt = CalibratedClassifierCV(base_clf, method='sigmoid', cv='prefit')
platt.fit(X_train, y_train)

# Compare calibration curves
prob_raw = base_clf.decision_function(X_test)
prob_cal = platt.predict_proba(X_test)[:, 1]

plt.plot(*calibration_curve(y_test, prob_raw, n_bins=10)[:2], label='Raw')
plt.plot(*calibration_curve(y_test, prob_cal, n_bins=10)[:2], label='Platt')
plt.plot([0, 1], [0, 1], 'k--')
plt.xlabel('Mean Predicted Probability')
