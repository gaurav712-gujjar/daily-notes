# Untitled Note - 1445

**Category:** Machine Learning  
**Date:** 2026-12-16 (morning)

---

# Sharpness‑Aware Minimization Optimization

Sharpness‑Aware Minimization (SAM) is a recent training technique that seeks model parameters residing in *flat* minima of the loss landscape. Instead of minimizing the loss at the current weights θ, SAM first perturbs the weights in the direction that maximally increases the loss within a small ℓ₂‑ball (radius ρ), then updates the original weights to reduce this *worst‑case* loss. Formally:

\[
\min_{\theta}\;\max_{\|\epsilon\|_2 \le \rho}\; \mathcal{L}\bigl(f_{\theta+\epsilon}(x), y\bigr)
\]

By encouraging flat minima, SAM improves generalization, especially on noisy or small datasets, and often yields higher test accuracy without changing model architecture.

### When to use SAM
- **Computer vision** (e.g., ResNet, ViT) where small accuracy gains matter.  
- **Natural language processing** fine‑tuning large transformers.  
- **Imbalanced or noisy data** where over‑fitting is a risk.  
- Any setting where you already use a standard optimizer (SGD/Adam) and can afford roughly 2× the forward‑backward cost per step.

### Minimal PyTorch example

```python
import torch, torch.nn as nn, torch.optim as optim
from torch.nn
