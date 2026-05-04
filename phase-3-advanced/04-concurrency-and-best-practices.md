# 04: Concurrency & Best Practices

## Overview

Real-world Python programs often need to do multiple things "at once" — fetch URLs, handle requests, process files. Python offers threading, multiprocessing, and asyncio for different concurrency needs. Equally important: writing clean, testable, well-structured code. This final topic covers concurrency fundamentals and the practices that separate good Python from great Python.

## Key Concepts

- **Threading**: multiple threads share memory — good for I/O-bound work (network, files)
- **Multiprocessing**: separate processes with separate memory — good for CPU-bound work
- **asyncio**: single-threaded cooperative concurrency — excellent for high-concurrency I/O
- **PEP 8** is Python's style guide — follow it; use a linter
- **pytest** is the standard testing framework — learn it early
- Type hints improve readability and tooling (though they're optional)

## Explanation

### The GIL

Python has a Global Interpreter Lock (GIL) — only one thread executes Python bytecode at a time. This means:

- **Threading** is good for I/O-bound tasks (threads release the GIL while waiting on I/O)
- **Threading** does NOT help with CPU-bound tasks (parsing, computation)
- **Multiprocessing** bypasses the GIL — each process has its own Python interpreter
- **asyncio** is typically better than threading for high-concurrency I/O

### Threading

```python
import threading
import time

def download(url, result, index):
    """Simulate downloading a URL."""
    time.sleep(1)   # simulates network latency
    result[index] = f"Content of {url}"

urls = ["https://a.com", "https://b.com", "https://c.com"]
results = [None] * len(urls)

threads = []
for i, url in enumerate(urls):
    t = threading.Thread(target=download, args=(url, results, i))
    threads.append(t)
    t.start()

for t in threads:
    t.join()   # wait for all threads to finish

print(results)   # all three downloaded "simultaneously"
```

### ThreadPoolExecutor (Preferred)

`concurrent.futures` provides a higher-level, safer API:

```python
from concurrent.futures import ThreadPoolExecutor, as_completed
import time

def fetch(url):
    time.sleep(0.5)   # simulate I/O
    return f"data from {url}"

urls = ["https://a.com", "https://b.com", "https://c.com"]

with ThreadPoolExecutor(max_workers=4) as executor:
    futures = {executor.submit(fetch, url): url for url in urls}
    for future in as_completed(futures):
        url = futures[future]
        try:
            result = future.result()
            print(f"{url}: {result}")
        except Exception as e:
            print(f"{url} failed: {e}")
```

### asyncio

asyncio uses a single-threaded event loop with `async`/`await` syntax:

```python
import asyncio
import time

async def fetch(session, url):
    """Coroutine — can be suspended while waiting."""
    await asyncio.sleep(0.5)   # non-blocking wait (simulates network I/O)
    return f"data from {url}"

async def main():
    urls = ["https://a.com", "https://b.com", "https://c.com"]
    # Run all coroutines concurrently
    results = await asyncio.gather(*[fetch(None, url) for url in urls])
    for result in results:
        print(result)

asyncio.run(main())   # entry point for async programs
```

In real code, use `aiohttp` for HTTP and `asyncpg` for PostgreSQL — these are async-native libraries.

### When to Use What

| Scenario | Solution |
|----------|----------|
| High-concurrency I/O (web scraping, APIs) | `asyncio` |
| Simple parallel I/O (a few requests) | `ThreadPoolExecutor` |
| CPU-bound (data processing, image manipulation) | `ProcessPoolExecutor` |
| Background thread (simple) | `threading.Thread` |

### PEP 8 — Code Style

Key rules (enforce with `ruff` or `flake8`):

```python
# Naming
variable_name = 1           # snake_case for variables and functions
CONSTANT_VALUE = 42         # UPPER_SNAKE_CASE for constants
class MyClass:              # PascalCase for classes

# Spacing
x = x + 1                  # spaces around operators
result = func(arg1, arg2)   # no spaces inside parentheses
def func(a, b, c=10):       # no space around default value =

# Line length: 79 chars (many projects use 88 with black formatter)

# Blank lines: 2 between top-level definitions, 1 between methods
def func_one():
    pass


def func_two():
    pass

# Imports: one per line, standard lib first, then third-party, then local
import os
import sys

import requests

from myapp import utils
```

### Type Hints

Optional but highly recommended — improves readability and enables IDE autocompletion:

```python
def greet(name: str) -> str:
    return f"Hello, {name}"

def process(items: list[int], multiplier: float = 1.0) -> list[float]:
    return [x * multiplier for x in items]

# For complex types, use typing module
from typing import Optional, Union, Any

def find(name: str) -> Optional[str]:   # might return None
    ...

# Python 3.10+ simplified union syntax
def parse(value: int | str) -> int:
    ...
```

Run `mypy script.py` to type-check your code statically.

### Testing with pytest

```python
# test_math_utils.py

def add(a, b):
    return a + b

def divide(a, b):
    if b == 0:
        raise ZeroDivisionError("cannot divide by zero")
    return a / b


# pytest automatically discovers functions starting with test_
def test_add_integers():
    assert add(2, 3) == 5

def test_add_negative():
    assert add(-1, -1) == -2

def test_divide_normal():
    assert divide(10, 2) == 5.0

def test_divide_by_zero():
    import pytest
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)

def test_divide_returns_float():
    result = divide(7, 2)
    assert isinstance(result, float)
    assert abs(result - 3.5) < 1e-9   # float comparison with tolerance
```

Run tests:
```bash
pip install pytest
pytest test_math_utils.py -v
pytest .                    # discover all test files in current dir
pytest -k "test_divide"     # run only matching tests
```

### Project Structure

A typical small Python project:

```
myproject/
├── README.md
├── requirements.txt
├── pyproject.toml       # or setup.py for packaging
├── src/
│   └── myproject/
│       ├── __init__.py
│       ├── main.py
│       └── utils.py
└── tests/
    ├── __init__.py
    ├── test_main.py
    └── test_utils.py
```

## Example

```python
# concurrency_best_practices.py — async I/O simulation + tests

import asyncio
import time
from concurrent.futures import ThreadPoolExecutor
from typing import Optional

# --- Simulated async operations ---
async def fetch_user(user_id: int) -> dict:
    """Simulate fetching a user from an API."""
    await asyncio.sleep(0.1)   # simulated network delay
    return {"id": user_id, "name": f"User{user_id}", "active": user_id % 3 != 0}

async def fetch_posts(user_id: int) -> list[dict]:
    """Simulate fetching posts for a user."""
    await asyncio.sleep(0.15)
    return [
        {"id": i, "user_id": user_id, "title": f"Post {i} by User{user_id}"}
        for i in range(1, 4)
    ]

async def get_user_with_posts(user_id: int) -> Optional[dict]:
    """Fetch user and their posts concurrently."""
    # Run both fetches at the same time
    user, posts = await asyncio.gather(
        fetch_user(user_id),
        fetch_posts(user_id)
    )
    if not user["active"]:
        return None
    return {**user, "posts": posts}

async def main():
    start = time.perf_counter()

    # Fetch 5 users concurrently
    results = await asyncio.gather(*[get_user_with_posts(i) for i in range(1, 6)])
    active = [r for r in results if r is not None]

    elapsed = time.perf_counter() - start
    print(f"Fetched {len(active)} active users in {elapsed:.2f}s")
    print(f"(Sequential would take ~{len(results) * 0.25:.2f}s)")

    for user in active:
        print(f"\n{user['name']} ({len(user['posts'])} posts):")
        for post in user["posts"][:2]:
            print(f"  - {post['title']}")

asyncio.run(main())

# --- ThreadPoolExecutor for CPU-ish work ---
def count_primes_in_range(start: int, end: int) -> int:
    """Count primes in [start, end)."""
    count = 0
    for n in range(start, end):
        if n < 2:
            continue
        if all(n % i != 0 for i in range(2, int(n**0.5) + 1)):
            count += 1
    return count

ranges = [(0, 5000), (5000, 10000), (10000, 15000), (15000, 20000)]

with ThreadPoolExecutor(max_workers=4) as executor:
    start = time.perf_counter()
    futures = [executor.submit(count_primes_in_range, *r) for r in ranges]
    total = sum(f.result() for f in futures)
    elapsed = time.perf_counter() - start

print(f"\nPrimes below 20000: {total} (found in {elapsed:.3f}s with threads)")
```

## Exercise

**Build a simple async URL checker.**

Create `url_checker.py` that:

1. Has an `async def check_url(url: str) -> dict` function that:
   - Simulates checking a URL with `await asyncio.sleep(random.uniform(0.1, 0.5))`
   - Returns `{"url": url, "status": "ok" | "timeout" | "error", "latency_ms": float}`
   - Randomly assigns status (70% ok, 20% timeout, 10% error) using `random.choices`

2. Has an `async def check_all(urls: list[str]) -> list[dict]` that checks all URLs concurrently using `asyncio.gather`

3. Has a `generate_report(results: list[dict]) -> str` (not async) that returns a formatted summary string showing total checked, counts by status, and average latency for "ok" URLs

4. A main block using `asyncio.run()` that checks 10 URLs, prints results, and saves the report to `url_report.txt`

Also write at least 2 `pytest`-style tests for `generate_report` (it's a pure function — easy to test).

**Hint:** `asyncio.gather(*[check_url(url) for url in urls])` runs all checks concurrently.

## What's Next

Congratulations — you've completed the Python learning plan! From here, pick a domain:
- **Web**: FastAPI (async, modern) or Django (batteries-included)
- **Data**: pandas, numpy, matplotlib
- **Automation**: requests, BeautifulSoup, subprocess
- **Testing**: deeper pytest — fixtures, parametrize, mocking
- **Type safety**: mypy or pyright for strict type checking
