# Untitled Note - 1848

**Category:** Deep Learning  
**Date:** 2026-11-29 (afternoon)

---

# Mish Activation Function

The Mish activation is a smooth, non‑monotonic function defined as  

\[
\text{Mish}(x)=x\;\tanh\!\big(\ln(1+e^{x})\big)
\]

It behaves like a soft‑ReLU for large positive inputs, but unlike ReLU it retains a small negative slope, preserving gradient flow for negative values. The smooth curvature helps mitigate the “dying neuron” problem and often yields better feature representation than ReLU or Swish.

**Why use Mish?**  
- **Improved generalization**: Empirical studies show modest accuracy gains on image classification (e.g., ImageNet) and object detection benchmarks.  
- **Stable training**: The bounded gradient for negative inputs reduces gradient explosion, especially in very deep networks.  
- **Compatibility**: Mish can replace any activation layer without architectural changes, making it a drop‑in improvement for CNNs, transformers, and GAN generators.

**Typical use‑cases**  
- Vision models where fine‑grained feature extraction matters (e.g., medical imaging).  
- Generative models where smoother gradients help stabilize adversarial training.  
- Any deep stack where ReLU suffers from dead units.

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class Mish(nn.Module):
    def forward(self, x):
        return x * torch.tanh(F.softplus(x))

# Example: simple ConvNet with Mish
class ConvNet(nn.Module):
    def __init__(self):
        super().__init__()
        self.conv = nn.Conv2d(3, 32, 3, padding=1)
        self.act  = Mish()
        self.fc   = nn.Linear(32 * 32 * 32, 10)

    def forward(self, x):
        x = self.act(self.conv(x))
        x = F.adaptive_avg_pool2d(x, 1).view(x.size(0), -1)
        return self.fc(x)
```

Mish’s smooth, self‑regular
