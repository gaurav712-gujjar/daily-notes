# Prototypical Networks

**Category:** Machine Learning  
**Date:** 2026-12-23 (morning)

---

# Prototypical Networks for Few‑Shot Classification

Prototypical Networks (ProtoNets) are a metric‑based meta‑learning approach designed to solve few‑shot classification problems, where only a handful of labeled examples per class are available. During training, the model learns an embedding function \(f_{\theta}\) that maps inputs to a feature space. For each episode (a simulated few‑shot task), it computes a **prototype** for every class by averaging the embeddings of its support examples:

\[
c_k = \frac{1}{|S_k|}\sum_{(x_i,y_i)\in S_k} f_{\theta}(x_i)
\]

A query point is then classified by measuring its distance (typically Euclidean) to each prototype and applying a softmax over the negative distances. The loss is the cross‑entropy between the predicted probabilities and the true labels.

**Why use it?**  
- **Data‑efficient:** Works well when only 1–5 labeled samples per class exist.  
- **Fast inference:** No fine‑tuning required; classification is a simple nearest‑prototype lookup.  
- **Flexibility:** Can be extended to other distance metrics, hierarchical prototypes, or transductive settings.

**Typical applications** include image recognition with scarce annotations, medical imaging where labeling is costly, and NLP tasks like intent detection with limited examples.

```python
import torch, torch.nn.functional as F
from torch import nn

class ProtoNet(nn.Module):
    def __init__(self, encoder):
        super().__init__()
        self.encoder = encoder          # any CNN or transformer

    def forward(self, support, support_labels, query):
        # embed
        z_support = self.encoder(support)      # (N_s, d)
        z_query   = self.encoder(query)        # (N_q, d)

        # compute class prototypes
        classes = torch.unique(support_labels)
        prototypes = []
        for c in classes:
            mask = support_labels == c
            prototypes.append(z_support[mask].mean(0))
        prototypes = torch.stack(prototypes)   # (C, d)

        # distances and probabilities
        dists = torch.cdist(z_query, prototypes)   # (N_q, C)
        probs = F.softmax(-dists, dim=1)
        return probs
```

The model is trained by sampling episodes from a large **base** dataset, enabling it to generalize to new **novel** classes at test time.
