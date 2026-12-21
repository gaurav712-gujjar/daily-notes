# Untitled Note - 1953

**Category:** Deep Learning  
**Date:** 2026-12-21 (afternoon)

---

# MixUp Data Augmentation

MixUp is a simple yet powerful data‑augmentation technique that creates new training samples by linearly interpolating pairs of examples and their labels. Formally, for two inputs \\((x_i, y_i)\\) and \\((x_j, y_j)\\), MixUp generates  

\[
\tilde{x}= \lambda x_i + (1-\lambda) x_j,\qquad
\tilde{y}= \lambda y_i + (1-\lambda) y_j,
\]

where \\(\lambda \sim \text{Beta}(\alpha,\alpha)\\) and \\(\alpha > 0\\) controls the strength of mixing. The model is then trained to predict the soft label \\(\tilde{y}\\).

**Why use it?**  
- **Regularization**: Encourages the network to behave linearly between training points, reducing over‑fitting.  
- **Robustness**: Improves resistance to adversarial perturbations and noisy labels.  
- **Performance**: Consistently boosts accuracy on image classification benchmarks (e.g., CIFAR‑10/100, ImageNet).

**Typical use‑cases**  
- Image classification pipelines where label noise is a concern.  
- Transfer learning scenarios to fine‑tune pretrained backbones with limited data.

**PyTorch example**

```python
import torch
import torch.nn.functional as F
from torch.utils.data import DataLoader
from
