# Untitled Note - 0442

**Category:** Deep Learning  
**Date:** 2026-12-04 (morning)

---

# Weight Standardization

Weight Standardization (WS) is a simple re‑parameterization of convolutional kernels that normalizes each filter to have zero mean and unit variance **before** the convolution operation. Formally, for a weight tensor `W ∈ ℝ^{C_out×C_in×k_h×k_w}`, WS computes  

\[
\hat{W}_{i} = \frac{W_{i} - \mu_i}{\sigma_i},
\]

where `μ_i` and `σ_i` are the mean and standard deviation of the *i*‑th filter. The normalized weights replace the original ones during the forward pass, while gradients are back‑propagated to the raw parameters.

### Why use it?

- **Stabilizes training** of deep CNNs, especially when batch sizes are small and Batch Normalization becomes noisy.
- **Improves convergence** of architectures that already use Group Normalization or Layer Normalization, complementing them.
- **Reduces internal covariate shift** at the weight level, leading to smoother loss landscapes and sometimes higher accuracy on vision tasks such as ImageNet or semantic segmentation.

### Practical usage

WS is often combined with Group Normalization (GN) in modern backbones like ResNeSt or EfficientNet‑V2. It requires virtually no extra computation and can be turned on with a single line in popular libraries.

```python
import torch.nn as nn
import torch.nn.utils.weight_norm as wn

class WSConv2d(nn.Conv2d):
    def forward(self, x):
        # Standardize each filter
        w = self.weight
        w_mean = w.mean(dim=[1,2,3], keepdim=True)
        w_std  = w.std(dim=[1,2,3], keepdim=True) + 1e-5
        w = (w - w_mean) / w_std
        return nn.functional.conv2d(x, w, self.bias, self.stride,
                                    self.padding, self.dilation, self.groups)

# Example block
block = nn.Sequential(
    WSConv2d(64, 128, kernel_size=3, padding=1),
    nn.GroupNorm(32, 128),
    nn.ReLU(inplace
