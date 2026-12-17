# Async Await in Python

**Category:** Python  
**Date:** 2026-12-17 (afternoon)

---

# Async/Await in Python

**Concept**  
`async` and `await` are keywords that enable native asynchronous programming in Python. Functions defined with `async def` become *coroutines*, which can pause execution at `await` points, allowing other coroutines to run without blocking the thread. Under the hood they are scheduled by an *event loop* (e.g., `asyncio.run`).

**Why/Where it’s used**  
- I/O‑bound workloads such as web requests, database calls, or file operations where waiting dominates CPU time.  
- High‑concurrency servers (e.g., FastAPI, aiohttp) that need to handle thousands of connections with a single thread.  
- Situations where thread‑based concurrency would add overhead or cause race conditions.

**Quick Example**

```python
import asyncio
import aiohttp

async def fetch(url):
    async with aiohttp.ClientSession() as session:
        async with session.get(url) as resp:
            return await resp.text()          # pause until response arrives

async def main():
    urls = [
        "https://python.org",
        "https://pypi.org",
        "https://docs.python.org/3/library/asyncio.html",
    ]
    tasks = [fetch(u) for u in urls]          # create coroutine objects
    results = await asyncio.gather(*tasks)    # run them concurrently
    for i, content in enumerate(results):
        print(f"URL {i+1} length: {len(content)}")

# Entry point
asyncio.run(main())
```

In this snippet, three HTTP requests are launched concurrently. While one request waits for network I/O, the event loop switches to another, achieving high throughput with minimal code complexity.

---
