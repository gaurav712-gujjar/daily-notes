# Neural Architecture Search

**Category:** AI/ML Concepts  
**Date:** 2026-12-06 (morning)

---

# Neural Architecture Search (NAS)

Neural Architecture Search automates the design of deep‑learning models by treating the architecture itself as a learnable object. Instead of manually selecting the number of layers, filter sizes, or connectivity patterns, NAS defines a **search space** (possible configurations) and an **optimization strategy** (e.g., reinforcement learning, evolutionary algorithms, or gradient‑based methods) that explores this space to maximize a validation metric such as accuracy or latency.

**Why it matters:** Hand‑crafting architectures is time‑consuming and often biased toward familiar patterns. NAS can discover novel topologies that outperform human‑designed models, especially for resource‑constrained settings (mobile, edge) where trade‑offs between accuracy, FLOPs, and memory are critical. Companies like Google (AutoML) and Facebook (FBNet) have leveraged NAS to produce state‑of‑the‑art models for image classification and language tasks.

**Simple example (gradient‑based NAS with `torch.nn` and `torch.nn.functional`):**

```python
import torch, torch.nn as nn, torch.nn.functional as F
from torch.nn.utils import prune

class SearchableBlock(nn.Module):
    def __init__(self, C_in, C_out):
        super().__init__()
        self.op_choices = nn.ModuleList([
            nn.Conv2d(C_in, C_out, 3, padding=1),
            nn.Conv2d(C_in, C_out, 5, padding=2),
            nn.MaxPool2d(3, stride=1, padding=1)
        ])
        # architecture parameters α (softmax over ops)
        self.alpha = nn.Parameter(torch.randn(len(self.op_choices)))

    def forward(self, x):
        weights = F.softmax(self.alpha, dim=0)
        out = sum(w * op(x) for w, op in zip(weights, self.op_choices))
        return out

# tiny search net
class TinyNAS(nn.Module):
    def __init__(self):
        super().__init__()
        self.block = SearchableBlock(3, 16)
        self.fc = nn.Linear(16*32*32, 10)

    def forward(self, x):
        x = self.block(x)
        x = x.view(x.size(0), -1)
        return self.fc(x)
```

During training, the `alpha` parameters are updated alongside the weights, gradually biasing the network toward the most promising operations. After convergence, the highest‑weight operation for each block is kept, yielding the final architecture.

---
