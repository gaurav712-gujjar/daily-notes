# Untitled Note - 1816

**Category:** Generative AI  
**Date:** 2026-12-13 (morning)

---

# Reinforcement Learning from Human Feedback (RLHF)

Reinforcement Learning from Human Feedback (RLHF) is a training paradigm that aligns generative models—especially large language models (LLMs)—with human preferences. Instead of relying solely on next‑token likelihood from massive text corpora, RLHF first gathers a dataset of human‑rated model outputs (e.g., rankings or binary approvals). A reward model is then trained to predict these human scores. Finally, the base model is fine‑tuned with a reinforcement learning algorithm (commonly Proximal Policy Optimization, PPO) that maximizes the learned reward while preserving fluency.

**Why it matters**  
- **Safety & alignment**: RLHF steers models away from toxic, misleading, or unhelpful generations.  
- **Task adaptation**: It enables rapid customization for specific domains (customer support, code assistance) without exhaustive labeled data.  
- **Performance boost**: Human‑guided reward signals often yield higher user satisfaction than pure likelihood training.

**Typical workflow**  
1. **Collect**: Prompt the base model, have humans rank or label the responses.  
2. **Train reward model**: Supervised learning to predict human scores.  
3. **RL fine‑tune**: Use PPO to adjust the policy (the LLM) to maximize the reward model’s output.

**Simple code sketch (using 🤗 TRL)**

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from trl import PPOTrainer, PPOConfig, RewardModel

model_name = "gpt2"
tokenizer = AutoTokenizer.from_pretrained(model_name)
policy = AutoModelForCausalLM.from_pretrained(model_name)

# 1️⃣ Reward model (trained on human rankings)
reward = RewardModel.from_pretrained("path/to/reward-model")

# 2️⃣ PPO trainer
config =
