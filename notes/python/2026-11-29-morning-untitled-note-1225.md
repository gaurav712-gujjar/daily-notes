# Untitled Note - 1225

**Category:** Python  
**Date:** 2026-11-29 (morning)

---

# ExitStack Context Manager

`contextlib.ExitStack` is a flexible helper that lets you dynamically enter and exit an arbitrary number of context managers. Unlike a static `with` statement, where the number of resources must be known at write‑time, `ExitStack` can register cleanup callbacks or context managers at runtime, making it ideal for situations like opening a variable number of files, handling temporary resources, or combining third‑party context managers that may be optional.

**When to use it**
- **Dynamic resource handling** – you don’t know ahead of time how many files, network connections, or locks you’ll need.
- **Conditional cleanup** – register a cleanup action only if a certain branch
