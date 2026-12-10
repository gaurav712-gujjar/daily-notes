# Untitled Note - 1846

**Category:** Python  
**Date:** 2026-12-10 (morning)

---

# functools.singledispatch – Single‑Dispatch Generic Functions

`functools.singledispatch` turns a regular function into a **generic function** that can behave differently based on the type of its first argument.  
You register type‑specific implementations with the `@func.register` decorator; the original function serves as the default fallback. This mimics method overloading found in statically‑typed languages, but keeps the API simple and Pythonic.

**When to use it**  
- When you need clean, extensible handling of many input types (e.g., serializing objects, formatting values).  
- To avoid long `if‑elif‑else isinstance(...)` chains that become hard to maintain.  
- In libraries that expose a single public function while allowing users to plug in custom behaviours for their own classes.

**Example**

```python
from functools import singledispatch
import json

@singledispatch
def to_json(obj):
    """Fallback: try the object's __dict__."""
    return json.dumps(obj.__dict__)

@to_json.register
def _(obj: list):
    return json.dumps([to_json(item) for item in obj])

@to_json.register
def _(obj: dict):
    return json.dumps({k: to_json(v) for k, v in obj.items()})

# Custom class
class Point:
    def __init__(self, x, y):
        self.x, self.y
