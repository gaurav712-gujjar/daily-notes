# Mish Activation Function

**Category:** Deep Learning  
**Date:** 2026-12-03 (morning)

---

# Mish Activation Function

Mish is a smooth, non‑monotonic activation introduced in 2019 that often outperforms ReLU, Swish, and other functions on image‑classification and language‑modeling tasks. It is defined as  

\[
\text{Mish}(x) = x \cdot \tanh(\ln(1 + e^{x}))
\]

The formulation yields a soft‑clipping effect for negative inputs while preserving a near‑linear response for large positives. Because the derivative is also smooth, gradients flow more consistently, reducing dead‑neuron problems and improving feature diversity.

**When to use it**  
- Deep convolutional networks where ReLU‑based models plateau.  
- Transformer‑style architectures that benefit from smoother non‑linearities.  
- Scenarios demanding better generalization without extra parameters.

**PyTorch example**

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class Mish(nn.Module):
    def forward(self, x):
        return x * torch.tanh(F.softplus(x))

# usage in a simple conv block
class ConvBlock(nn.Module):
    def __init__(self, in_ch, out_ch):
        super().__init__()
        self.conv = nn.Conv2d(in_ch, out_ch, kernel_size=3, padding=1)
        self.act  = Mish()

    def forward(self, x):
        return self.act(self.conv(x))
```

Mish adds virtually no computational overhead (it uses only existing torch ops) and can be swapped in place of ReLU to test its impact on model accuracy.
