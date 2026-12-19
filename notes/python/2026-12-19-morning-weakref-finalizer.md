# Weakref Finalizer

**Category:** Python  
**Date:** 2026-12-19 (morning)

---

# weakref.finalize

`weakref.finalize` is a utility in Python’s **weakref** module that lets you register a callback to be executed when an object is about to be garbage‑collected. Unlike the `__del__` destructor, the finalizer runs *exactly once* and does not interfere with reference cycles, because the callback holds only a weak reference to the target object.

### When to use it
- **Resource cleanup** for objects that manage external resources (files, sockets, GPU memory) where deterministic `close`/`release` calls are preferred but may be missed.
- **Avoiding reference‑cycle pitfalls**: `__del__` may never run if the object participates in a cycle; `finalize` sidesteps this.
- **Testing and debugging**: attach a hook to verify that objects are being reclaimed as expected.

### Basic pattern
```python
import weakref

class TempFile:
    def __init__(self, path):
        self.path = path
        self._finalizer = weakref.finalize(self, self._cleanup, path)

    @staticmethod
    def _cleanup(path):
        print(f"Removing temporary file: {path}")
        # os.remove(path)  # actual deletion

# Usage
tmp = TempFile("/tmp/data.txt")
del tmp          # <-- triggers the finalizer, prints the message
```

The `finalize` object returned (`self._finalizer`) can also be queried (`.alive`) or manually invoked (`.detach()`). Because the callback receives only the arguments you pass, you can keep heavy resources out of the closure, ensuring the finalizer itself does not prevent collection.

**Key points**
- Works with any object, even those in reference cycles.
- Runs at interpreter shutdown if the object still exists.
- Safe alternative to `__del__` for reliable cleanup.

---
