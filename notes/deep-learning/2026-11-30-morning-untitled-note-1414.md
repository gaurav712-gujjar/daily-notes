# Untitled Note - 1414

**Category:** Deep Learning  
**Date:** 2026-11-30 (morning)

---

# Sharpness‑Aware Minimization (SAM)

Sharpness‑Aware Minimization is an optimizer‑level regularization technique that seeks model parameters lying in *flat* minima of the loss landscape. Unlike standard SGD or Adam which only minimize the loss value at the current parameters θ, SAM first perturbs θ in the direction that maximally increases the loss within a bounded ε‑ball, then updates θ to reduce this *worst‑case* loss. Formally:

1. **Adversarial step**  
   \[
   \hat\theta = \theta + \rho \frac{\nabla_\theta L(\theta)}{\|\nabla_\theta L(\theta)\|}
   \]
2. **Descent step**  
   \[
   \theta \leftarrow \theta - \eta \,\nabla_\theta L(\hat\theta)
   \]

where ρ controls the radius of the perturbation and η is the learning rate. By training against the most “sharp” local perturbation, SAM implicitly encourages flatter basins that generalize better.

### When to use SAM
- **Computer vision** models (e.g., ResNet, ViT) where small gains in top‑1 accuracy matter.  
- **Natural language processing** fine‑tuning, especially for low‑resource tasks.  
- Situations with limited data or high risk of over‑fitting; SAM acts as a robust regularizer without adding extra parameters.

### PyTorch example

```python
import torch, torch.nn as nn, torch.optim as optim
from torch.optim import Adam
from torch.nn import functional as F

class SAM(optim.Optimizer):
    def __init__(self, params, base_optimizer, rho=0.05, **kwargs):
        self.base_optimizer = base_optimizer(params, **kwargs)
        self.rho
