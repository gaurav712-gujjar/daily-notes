# Vision Transformer

**Category:** Deep Learning  
**Date:** 2026-12-27 (afternoon)

---

# Vision Transformer (ViT)

The Vision Transformer adapts the Transformer architecture—originally designed for NLP—to image classification. An image is split into a grid of fixed‑size patches (e.g., 16 × 16 pixels), each flattened and linearly projected to a token embedding. A learnable class token is prepended, and positional embeddings are added to retain spatial order. The resulting sequence is fed to standard multi‑head self‑attention layers, followed by a MLP head that predicts class probabilities.

**Why it matters**  
ViT scales exceptionally well with data and compute: when trained on large datasets (e.g., ImageNet‑21k or JFT‑300M), it matches or surpasses convolutional networks while using fewer inductive biases. Its pure attention mechanism simplifies architecture design, enables easy transfer to downstream vision tasks (segmentation, detection) via fine‑tuning, and integrates seamlessly with multimodal models.

**Typical usage**  
- Pre‑training on massive image corpora, then fine‑tuning on a specific task.  
- Serving as a backbone in vision‑language models (e.g., CLIP).  
- Research on hybrid CNN‑ViT designs for faster convergence on modest datasets.

**Minimal PyTorch example**

```python
import torch, torch.nn as nn
from torchvision import transforms
from torch.utils.data import DataLoader
from timm import create_model   # timm provides pretrained ViT

# Load a pretrained ViT‑B/16
model = create_model('vit_base_patch16_224', pretrained=True)
model.head = nn.Linear(model.head.in_features, 10)   # adapt to 10 classes
model.eval()

# Dummy image batch (batch, 3, 224, 224)
x = torch.randn(4, 3, 224, 224)
with torch.no_grad():
    logits = model(x)          # (4, 10)
    preds = logits.argmax(dim=-1)
print(preds)
```

The snippet shows loading a pretrained ViT, swapping the classification head, and running a forward pass on a batch of images.

---
