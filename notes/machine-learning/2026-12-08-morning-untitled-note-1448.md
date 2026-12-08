# Untitled Note - 1448

**Category:** Machine Learning  
**Date:** 2026-12-08 (morning)

---

# Follow-The-Regularized-Leader Optimizer

The Follow‑The‑Regularized‑Leader (FTRL) optimizer is an online learning algorithm that combines **gradient descent** with a **proximal regularizer**. At each step it solves a simple convex problem that “follows” the cumulative gradient (the *leader*) while penalizing large parameter updates through a regularizer such as L1 or L2. This yields sparse models when L1 is used, making it ideal for high‑dimensional, sparse feature spaces.

**When to use it**  
- **Click‑through‑rate (CTR) prediction** and other ad‑tech problems where features are billions of one‑hot encoded IDs.  
- **Large‑scale linear models** (logistic regression, linear SVM) trained on streaming data.  
- Situations where you need **online updates** without re‑training from scratch and want built‑in sparsity.

**Key properties**

| Property | Effect |
|----------|--------|
| **L1 regularization** | Drives many weights to exactly zero → model compression. |
| **Adaptive learning rates** | Each coordinate gets its own step size based on past gradients. |
| **Memory efficiency** | Stores only accumulated gradients and per‑coordinate learning rates. |

**PyTorch example**

```python
import torch
import torch.nn as nn

# simple linear model for binary classification
model = nn.Linear(in_features=100_000, out_features=1, bias=False)

# FTRL with L1 (alpha) and L2 (beta) regularization
optimizer = torch.optim.Ftrl(
    model.parameters(),
    lr=0.1,          # base learning rate
