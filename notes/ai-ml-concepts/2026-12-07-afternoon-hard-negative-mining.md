# Hard Negative Mining

**Category:** AI/ML Concepts  
**Date:** 2026-12-07 (afternoon)

---

# Hard Negative Mining

Hard negative mining (also called hard example mining) is a training strategy that focuses the model on the most confusing or difficult negative samples—those that the current model mistakenly classifies as positive or scores highly for. Instead of feeding all negatives uniformly, the algorithm dynamically selects a subset of “hard” negatives each iteration, forcing the model to refine its decision boundary where it is weakest.

**Why it matters:**  
- **Imbalanced data:** In tasks like object detection, face verification, or metric learning, positives are scarce while negatives are abundant. Random negatives provide little learning signal.  
- **Faster convergence:** By concentrating on mistakes, the loss surface becomes steeper, leading to quicker improvements.  
- **Higher accuracy:** Models trained with hard negatives typically achieve better precision‑recall trade‑offs, especially in low‑false‑positive regimes.

**Typical use‑cases:**  
- Anchor‑based object detectors (e.g., Faster R-CNN) use IoU‑based hard negative mining to select background proposals.  
- Contrastive or triplet loss training for embeddings, where the hardest negative within a batch is chosen for each anchor.  
- Information retrieval ranking models that re‑rank candidate lists by focusing on top‑ranked incorrect results.

**Simple PyTorch example (triplet loss):**

```python
import torch
import torch.nn.functional as F

def hard_triplet_loss(embeddings, labels, margin=0.2):
    # pairwise distance matrix
    dist = torch.cdist(embeddings, embeddings, p=2)

    # mask for positives / negatives
    pos_mask = labels.unsqueeze(1) == labels.unsqueeze(0)
    neg_mask = ~pos_mask

    # hardest positive & negative for each anchor
    hardest_pos = (dist * pos_mask.float()).max(dim=1)[0]
    hardest_neg = (dist + 1e5 * pos_mask.float()).min(dim=1)[0]

    loss = F.relu(hardest_pos - hardest_neg + margin).mean()
    return loss
```

The function computes the hardest positive and negative distances per anchor, then applies the margin‑based triplet loss.

---
