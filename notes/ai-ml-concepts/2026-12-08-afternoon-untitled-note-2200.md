# Untitled Note - 2200

**Category:** AI/ML Concepts  
**Date:** 2026-12-08 (afternoon)

---

# Model‑Agnostic Meta‑Learning (MAML)

**What it is**  
MAML is a meta‑learning algorithm that trains a model’s parameters such that a small number of gradient steps on a new task produce good performance. It is “model‑agnostic” because it works with any model that is trained by gradient descent (e.g., CNNs, RNNs, transformers).

**Why/where it’s used**  
- **Few‑shot learning**: When only a handful of labeled examples are available for a new class or domain.  
- **Rapid adaptation**: Robotics or personalization systems that must adjust online with minimal data.  
- **Cross‑task generalization**: Enables a single backbone to quickly specialize to many related tasks (e.g., language adaptation, medical image segmentation).

**Core idea**  
During meta‑training, for each sampled task τ:

1. Compute adapted parameters θ′ = θ − α ∇₍θ₎ L₍τ₎(θ) using a few inner‑loop steps.  
2. Evaluate the loss of θ′ on a separate validation split of the same task.  
3. Update the original parameters θ by back‑propagating through the adaptation step(s) (outer‑loop).

The outer‑loop gradient pushes θ toward a region of the parameter space that is *easy to fine‑tune*.

**Simple PyTorch sketch**

```python
import torch, torch.nn as nn, torch.optim as optim

def inner_update(model, loss, lr):
    grads = torch.autograd.grad(loss, model.parameters(), create_graph=True)
    return [p - lr * g for p, g in zip(model.parameters(), grads)]

def maml_step(model, tasks, inner_lr, outer_opt):
    outer_opt.zero_grad()
    meta_loss = 0.0
    for x_spt, y_spt, x_qry, y_qry in tasks:   # support
