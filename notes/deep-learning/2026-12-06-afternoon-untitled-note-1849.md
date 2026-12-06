# Untitled Note - 1849

**Category:** Deep Learning  
**Date:** 2026-12-06 (afternoon)

---

# Sharpness‑Aware Minimization (SAM)

Sharpness‑Aware Minimization is an optimizer‑level regularization technique that seeks model parameters lying in **flat minima** of the loss landscape. Instead of minimizing only the empirical loss ℓ(θ), SAM solves a min‑max problem:  

\[
\min_{\theta}\; \max_{\|\epsilon\|_2 \le \rho}\; \ell(\theta + \epsilon),
\]

where ρ controls the size of a neighborhood around the current weights θ. By first taking a **worst‑case perturbation** ε that maximally increases the loss, then updating θ to reduce this perturbed loss, SAM encourages solutions that are robust to small weight changes, leading to better generalization and often higher test accuracy without extra data.

**Practical use‑cases**  
- Vision models (ResNet, ViT) where SAM routinely yields 0.5–1 % top‑1 gains.  
- NLP fine‑tuning, especially with limited downstream data.  
- Scenarios where over‑parameterized networks tend to overfit
