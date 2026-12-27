# Lookahead Optimizer

**Category:** AI/ML Concepts  
**Date:** 2026-12-27 (morning)

---

# Lookahead Optimizer

The Lookahead optimizer is a meta‑optimization technique that wraps around any existing optimizer (e.g., SGD, Adam). It maintains two sets of weights: **fast** weights that are updated every step by the inner optimizer, and **slow** weights that are periodically “looked‑ahead” to by pulling them toward the fast weights after *k* steps with a step size α. This simple coupling stabilizes training, often yielding faster convergence and better generalization without extra hyper‑parameters.

**When to use it**  
- Training deep neural nets where the base optimizer exhibits noisy updates (e.g., Adam on large language models).  
- Scenarios with limited compute budget; Lookahead adds negligible overhead but can reduce the number of epochs needed.  
- Fine‑tuning pretrained models where preserving learned representations is crucial.

**Key hyper‑parameters**  
- `k` – number of inner‑optimizer steps before a slow‑weight update (default 5).  
- `α` – interpolation factor between slow and fast weights (default 0.5).

### PyTorch example

```python
import torch
from torch import nn, optim
from torch_optimizer import Lookahead   # pip install torch_optimizer

model = nn.Sequential(nn.Linear(784, 256),
                      nn.ReLU(),
                      nn.Linear(256, 10))

base_opt = optim.Adam(model.parameters(), lr=1e-3)
optimizer = Lookahead(base_opt, k=5, alpha=0.5)

criterion = nn.CrossEntropyLoss()

for epoch in range(10):
    for xb, yb in train_loader:
        pred = model(xb)
        loss = criterion(pred, yb)
        loss.backward()
        optimizer.step()          # Lookahead handles both inner & slow updates
        optimizer.zero_grad()
```

In this snippet, `Lookahead` wraps Adam, automatically applying the slow‑weight interpolation every five steps. Empirically, this often yields smoother loss curves and higher validation accuracy compared to using Adam alone.

---
