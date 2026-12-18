# In-context Learning

**Category:** Generative AI  
**Date:** 2026-12-18 (afternoon)

---

# In‑Context Learning

**What it is**  
In‑context learning (ICL) lets a large language model (LLM) perform a new task by conditioning on a prompt that contains a few input‑output examples, without any gradient updates. The model treats the examples as part of its “context” and infers the underlying pattern, effectively “learning” on the fly.

**Why/where it’s used**  
- **Rapid prototyping** – test task formulations without costly fine‑tuning.  
- **Few‑shot scenarios** – when labeled data are scarce or expensive.  
- **Dynamic tasks** – adapt to changing instructions (e.g., custom chatbot personalities) by swapping prompts.  
- **Edge deployment** – avoid storing separate fine‑tuned checkpoints; a single base model can serve many tasks via prompt engineering.

**Quick example (OpenAI `gpt-3.5-turbo`)**

```python
import openai, os, json

openai.api_key = os.getenv("OPENAI_API_KEY")

few_shot_prompt = """Translate English to French.
English: I love programming.
French: J'adore programmer.

English: The weather is nice today.
French:"""

response = openai.ChatCompletion.create(
    model="gpt-3.5-turbo",
    messages=[{"role": "user", "content": few_shot_prompt}],
    temperature=0.0,
)

print(response.choices[0].message.content.strip())
# Expected output: "Il fait beau aujourd'hui."
```

The prompt supplies two translation pairs; the model infers the translation task and produces the French version of the third English sentence—all without any weight updates.

---
