# ReAct Prompting for Agentic LLMs

**Category:** Agentic AI  
**Date:** 2027-01-02 (manual)

---

# ReAct Prompting for Agentic LLMs

**Concept**  
ReAct (Reason+Act) prompting combines chain‑of‑thought reasoning with explicit action calls in a single LLM prompt. The model interleaves textual reasoning steps with tool‑use commands (e.g., `Search[query]`, `Lookup[id]`). The LLM decides when to think and when to act, enabling autonomous problem‑solving without external orchestration.

**Practical Use**  
- **Open‑ended QA**: Retrieve up‑to‑date facts via web search before answering.  
- **Data‑driven agents**: Query a database, perform calculations, and format results on the fly.  
- **Multi‑step planning**: Break complex tasks (e.g., itinerary planning) into reasoning → action → reasoning loops, reducing hallucination.  

**Typical Prompt Template**

```text
You are an agent that can both reason and use tools.

When you need external info, output a command in the form:
ACTION[tool_name, arguments]

Otherwise, continue reasoning in natural language.

Begin!

User: What is the current price of Bitcoin in USD and how does it compare to Jan 2023?

Assistant:
Thought: I need the latest price.
ACTION[search, "Bitcoin price today"]
...
Thought: Retrieve the Jan 2023 price from the database.
ACTION[lookup, "btc_price_2023-01"]
...
Answer: Bitcoin is $57,200, which is 30 % higher than the $44,000 price on Jan 1 2023.
```

The surrounding system parses `ACTION[...]` lines, executes the tool, and feeds the result back to the LLM for the next reasoning step.

**Key Benefits**
- **Self‑supervision**: The model decides when to invoke tools, mimicking human problem‑solving.  
- **Reduced hallucination**: Critical facts are fetched rather than fabricated.  
- **Modular extensibility**: New tools can be added without changing the prompt structure.

---
