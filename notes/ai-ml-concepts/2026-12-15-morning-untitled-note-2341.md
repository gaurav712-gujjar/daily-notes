# Untitled Note - 2341

**Category:** AI/ML Concepts  
**Date:** 2026-12-15 (morning)

---

# Sharpness‑Aware Minimization (SAM)

Sharpness‑Aware Minimization is an optimizer augmentation that seeks model parameters residing in *flat* regions of the loss landscape. Instead of only minimizing the loss at the current weights θ, SAM first perturbs the weights by a bounded adversarial step ε that maximizes the loss, then updates θ to minimize this *worst‑case* loss. Formally:

\[
\theta_{t+1} = \theta_t - \eta \nabla_\theta \max_{\|\epsilon\|\le\rho} \mathcal{L}(\theta_t + \epsilon)
\]

Flat minima tend to generalize better because small perturbations (e.g., from data noise or parameter quantization) cause less loss increase.

**When to use SAM**

- **Computer vision** and **NLP** tasks where standard SGD/Adam overfits on limited data.  
- **Continual learning** scenarios, as flat minima reduce catastrophic forgetting.  
- When training large models on noisy labels or with data augmentation, SAM can stabilize training without extra regularization.

**PyTorch example**

```python
import torch
from torch import nn, optim

class SAM(optim.Optimizer):
    def __init__(self, base_optimizer, rho=0.05, **kwargs):
        self.base_optimizer = base_optimizer
        self.rho = rho
        super().__init__(base_optimizer.param_groups, {})

    @torch.no_grad()
    def first_step(self, loss):
        loss.backward()
        grad_norm = torch.norm(
            torch.stack([p.grad.norm() for p in self.base_optimizer.param_groups[0]["params"]])
        )
        scale = self.rho / (grad_norm + 1e-12)
        for p in self.base_optimizer.param_groups[0]["params"]:
            if p.grad is None: continue
            e_w = p.grad * scale
            p.add_(e_w)               # ascent step
            p.state["e_w"] = e_w

    @torch.no_grad()
    def second_step(self, loss):
        loss.backward()
        for p in self.base_optimizer.param_groups[0]["params"]:
            if p.grad is None: continue
            p.sub_(p.state["e_w"])    # revert ascent
        self.base_optimizer.step()
        self.base_optimizer.zero_grad()

# usage
model = nn.Linear(784, 10)
base_opt = optim.SGD(model.parameters(), lr=0.1, momentum=0.9)
optimizer = SAM(base_opt, rho=0.05)

for x, y in loader
