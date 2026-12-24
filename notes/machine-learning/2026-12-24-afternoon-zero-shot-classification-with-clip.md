# Zero-shot Classification with CLIP

**Category:** Machine Learning  
**Date:** 2026-12-24 (afternoon)

---

# Zero‑shot Classification with CLIP

**Concept**  
Contrastive Language‑Image Pre‑training (CLIP) learns a joint embedding space for images and natural‑language texts by training on 400 M (image, caption) pairs. Two encoders – a vision transformer (or CNN) and a text transformer – map inputs to vectors that are aligned via a contrastive loss. After training, any textual label can be turned into an embedding, enabling classification without explicit examples for that label.

**Why / Where it’s used**  
- **Rapid prototyping:** Deploy classifiers for new categories instantly, without collecting labeled data.  
- **Cross‑modal retrieval:** Match images to queries or vice‑versa.  
- **Domain adaptation:** Works well when target domain differs from the source training set because the model leverages rich semantic information from language.  
- **Resource‑constrained settings:** Eliminates the need for costly annotation pipelines, useful in industry for monitoring rare events or emerging classes.

**Quick Example (PyTorch)**  

```python
import torch, clip, torchvision.transforms as T
from PIL import Image

device = "cuda" if torch.cuda.is_available() else "cpu"
model, preprocess = clip.load("ViT-B/32", device=device)

# Image to classify
img = preprocess(Image.open("sample.jpg")).unsqueeze(0).to(device)

# Candidate class names
class_names = ["cat", "dog", "bicycle", "airplane"]
text_tokens = clip.tokenize(class_names).to(device)

# Encode
with torch.no_grad():
    img_feat = model.encode_image(img)          # (1, D)
    txt_feat = model.encode_text(text_tokens)   # (N, D)

# Cosine similarity & prediction
logits = img_feat @ txt_feat.T                 # (1, N)
pred = class_names[logits.argmax().item()]
print(f"Predicted class: {pred}")
```

The model computes similarity between the image embedding and each label embedding; the highest similarity wins, achieving **zero‑shot** classification.

---
