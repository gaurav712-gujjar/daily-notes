# Gradient Accumulation

**Category:** AI/ML Concepts  
**Date:** 2026-12-04 (afternoon)

---

# Gradient Accumulation

Gradient accumulation is a training technique that simulates a larger batch size by summing (or averaging) gradients over several forward‑backward passes before performing a single optimizer step. Instead of feeding `batch_size = 1024` (which may exceed GPU memory), you can run four iterations with `batch_size = 256`, accumulate the gradients, and then update the model weights once. The effective batch size becomes `256 × 4 = 1024`.

**Why use it?**  
- **Memory constraints:** Enables training with large‑batch benefits (smoother convergence, better generalization) on limited hardware.  
- **Stable training:** Larger batches reduce gradient noise, improving learning‑rate schedules that assume a certain batch size.  
- **Distributed setups:** Accumulation can replace frequent synchronization in multi‑GPU settings, lowering communication overhead.

**Typical workflow (PyTorch)**  

```python
model.train()
optimizer = torch.optim.AdamW(model.parameters(), lr=3e-4)
accum_steps = 4               # number of mini‑batches to accumulate
optimizer.zero_grad()

for i, (x, y) in enumerate(dataloader):
    logits = model(x)
    loss = F.cross_entropy(logits, y) / accum_steps   # scale loss
    loss.backward()

    if (i + 1) % accum_steps == 0:
        optimizer.step()
        optimizer.zero_grad()
```

Key points: divide the loss by `accum_steps` to keep gradient magnitude consistent, and call `optimizer.step()` only after the desired number of steps. This simple trick unlocks large‑batch dynamics without extra hardware.
