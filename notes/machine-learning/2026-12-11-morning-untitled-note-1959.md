# Untitled Note - 1959

**Category:** Machine Learning  
**Date:** 2026-12-11 (morning)

---

# Instance Normalization

Instance Normalization (IN) is a normalization technique that normalizes each sample (instance) across its spatial dimensions independently for each channel. Formally, for an activation map \(x \in \mathbb{R}^{C \times H \times W}\),

\[
\hat{x}_{c,i,j}= \frac{x_{c,i,j}-\mu_{c}}{\sqrt{\sigma_{c}^{2}+\epsilon}},
\quad
\mu_{c}= \frac{1}{HW}\sum_{i,j}x_{c,i,j},
\quad
\sigma_{c}^{2}= \frac{1}{HW}\sum_{i,j}(x_{c,i,j}-\mu_{c})^{2}.
\]

Unlike BatchNorm, IN does not depend on other examples in the mini‑batch, making it robust to batch size and ideal for tasks where style or illumination varies per image.

**Why use it?**  
- **Style Transfer & Image Generation:** IN removes instance‑specific contrast, allowing a network to focus on content while style can be injected later.  
- **Domain Adaptation:** When each image comes from a different domain (e.g., medical scans), IN normalizes per‑image statistics without leaking information across samples.  
- **Small Batch Training:** Since it avoids batch statistics, it works well with batch size = 1, common in high‑resolution image models.

**PyTorch example**

```python
import torch
import torch.nn as nn

class ConvINBlock(nn.Module):
    def __init__(self, in_ch, out_ch, kernel=3, stride=1, padding=1):
        super().__init__()
        self.conv = nn.Conv2d(in_ch, out_ch, kernel, stride, padding)
        self.norm = nn.InstanceNorm2d(out_ch, affine=True)  # learnable scale & shift
        self.relu = nn.ReLU(inplace=True)

    def forward(self, x):
        return self.relu(self.norm(self.conv(x)))

# usage
x = torch.randn(4, 3, 256,
