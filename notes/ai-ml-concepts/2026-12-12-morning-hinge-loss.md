# Hinge Loss

**Category:** AI/ML Concepts  
**Date:** 2026-12-12 (morning)

---

# Hinge Loss  

The hinge loss is a margin‑based loss function primarily used for training linear classifiers such as Support Vector Machines (SVMs) and max‑margin neural networks. For a binary classification problem with true label \(y \in \{-1, +1\}\) and model output (logit) \(f(x)\), the loss is  

\[
\mathcal{L}_{\text{hinge}}(y, f(x)) = \max\bigl(0,\; 1 - y \cdot f(x)\bigr).
\]

If the prediction lies on the correct side of the margin (i.e., \(y\cdot f(x) \ge 1\)), the loss is zero; otherwise the penalty grows linearly with the distance from the margin. This encourages the model not just to classify correctly but also to push examples far from the decision boundary, yielding robust separators.

**Practical uses**  
- Classic hard‑margin and soft‑margin SVMs.  
- Deep learning models that need a max‑margin objective, e.g., “large‑margin softmax” for face recognition.  
- Structured prediction tasks where a margin between correct and incorrect outputs is desired.

**PyTorch example**

```python
import torch
import torch.nn as nn

# dummy batch: logits and labels (-1 or 1)
logits = torch.tensor([0.2, -0.5, 1.3, -2.0])
labels = torch.tensor([1., -1., 1., -1.])

hinge = nn.HingeEmbeddingLoss(margin=1.0)   # expects target = 1 (same) or -1 (different)
loss = hinge(logits, labels)
print(loss.item())
```

In this snippet `nn.HingeEmbeddingLoss` implements the hinge loss, treating each pair as “similar” (target = 1) or “dissimilar” (target = -1). The loss drives the model to keep similar pairs within the margin and push dissimilar pairs apart.

---
