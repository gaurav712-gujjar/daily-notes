# Untitled Note - 0342

**Category:** Generative AI  
**Date:** 2026-12-11 (afternoon)

---

# Low‑Rank Adaptation (LoRA)

LoRA is a parameter‑efficient fine‑tuning technique for large generative models, especially transformer‑based LLMs and diffusion models. Instead of updating all millions (or billions) of weights, LoRA injects two low‑rank matrices **ΔW = A · Bᵀ** into each target weight matrix **W**. During fine‑tuning only **A** and **B** are trained while the original **W** stays frozen. Because the rank *r* is tiny (e.g., 8‑64), the extra parameters are negligible, yet the model can quickly adapt to new tasks or domains.

**Why use LoRA?**  
- **Speed & memory:** Training requires far less GPU memory, enabling fine‑tuning on a single consumer GPU.  
- **Modularity:** Multiple LoRA adapters can be swapped in/out, allowing a single base model to serve many specialized versions.  
- **Preservation:** The original model’s capabilities remain intact, reducing catastrophic forgetting.

**Practical scenarios**  
- Customizing a pre‑trained text‑to‑image diffusion model for a specific artistic style.  
- Adapting a large language model to a company's internal documentation without exposing proprietary data.  
- Rapid prototyping of domain‑specific chat assistants.

**Example (Hugging Face PEFT)**  

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import LoraConfig, get_peft_model, prepare_model_for_int8_training

model_name = "gpt2-large"
model = AutoModel
