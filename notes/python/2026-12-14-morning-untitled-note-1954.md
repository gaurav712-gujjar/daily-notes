# Untitled Note - 1954

**Category:** Python  
**Date:** 2026-12-14 (morning)

---

# __class_getitem__ Magic Method

`__class_getitem__` is a special class method introduced in **PEP 560** (Python 3.7) that enables custom behavior for the subscription syntax (`MyClass[int]`). When a class is subscripted, Python first looks for a `__class_getitem__` attribute on the class and, if found, calls it with the indexing argument. This makes it possible to create generic‑like containers, perform type‑checking hooks, or return specialized subclasses.

### When to use it
- **Typing
