# Practice Scenarios: Python — Phase 3 (Advanced)

---

## Scenario 1: Memory-Efficient Log Pipeline

**Context:** Your server generates millions of log entries per day. Loading all logs into memory is impossible — you need a generator-based pipeline that processes them one at a time.

**Your Task:**
Build a lazy log processing pipeline using generator functions.

**Requirements:**
- `generate_logs(n)`: generator that yields `n` simulated log strings `"YYYY-MM-DD HH:MM:SS LEVEL message"`
- `parse_log(line)`: returns a dict `{date, time, level, message}`
- `filter_level(logs, level)`: generator that filters to a specific level
- `enrich(logs)`: generator that adds `"timestamp"` (combining date + time) to each parsed log dict
- Use `itertools.islice` to take only the first 5 ERRORs without consuming the whole stream
- Count total entries by level using a single pass (no storing all logs)

**Hint:** Chain generators: `enrich(filter_level(map(parse_log, generate_logs(100000)), "ERROR"))`. Each link in the chain is lazy.

## Solution

```python
import random
import itertools
from datetime import date, timedelta


def generate_logs(n):
    """Yield n simulated log entry strings."""
    levels = ["INFO", "INFO", "INFO", "WARNING", "ERROR"]  # INFO-heavy distribution
    messages = {
        "INFO": ["Server started", "User logged in", "Request processed", "Cache refreshed"],
        "WARNING": ["High memory usage", "Slow query detected", "Retry attempt"],
        "ERROR": ["Database connection failed", "Request timeout", "Unhandled exception"],
    }
    start = date(2024, 1, 1)
    for i in range(n):
        level = random.choice(levels)
        msg = random.choice(messages[level])
        day = start + timedelta(days=i // 1000)
        time_str = f"{(i % 24):02d}:{(i % 60):02d}:{(i % 60):02d}"
        yield f"{day} {time_str} {level} {msg}"


def parse_log(line):
    """Parse a log line into a dict."""
    parts = line.split(" ", 3)
    if len(parts) < 4:
        return None
    return {
        "date": parts[0],
        "time": parts[1],
        "level": parts[2],
        "message": parts[3],
    }


def filter_level(logs, level):
    """Generator: yield only logs matching the given level."""
    for log in logs:
        if log and log["level"] == level:
            yield log


def enrich(logs):
    """Generator: add a 'timestamp' field to each log dict."""
    for log in logs:
        log["timestamp"] = f"{log['date']}T{log['time']}"
        yield log


# --- Single-pass processing of 100,000 logs ---
N = 100_000
random.seed(42)

# We can't iterate the generator twice, so we use a tee or re-generate
# Here we generate separately for each task to keep it simple and demonstrable

# Task 1: Count by level (single pass)
random.seed(42)
counts = {}
for line in generate_logs(N):
    parsed = parse_log(line)
    if parsed:
        counts[parsed["level"]] = counts.get(parsed["level"], 0) + 1

print("Log counts by level:")
for level, count in sorted(counts.items()):
    print(f"  {level}: {count:,}")

# Task 2: First 5 ERRORs (without loading all logs)
random.seed(42)
parsed_stream = (parse_log(line) for line in generate_logs(N))
errors = filter_level(parsed_stream, "ERROR")
enriched_errors = enrich(errors)
first_5_errors = list(itertools.islice(enriched_errors, 5))

print("\nFirst 5 ERROR entries:")
for err in first_5_errors:
    print(f"  [{err['timestamp']}] {err['message']}")
```

---

## Scenario 2: Decorator-Powered API Rate Limiter

**Context:** You're building a client for a third-party API that allows only 5 calls per second. You need a reusable decorator that enforces this limit transparently.

**Your Task:**
Write a `rate_limit(calls_per_second)` decorator factory that throttles any function.

**Requirements:**
- `rate_limit(calls_per_second)`: returns a decorator that limits how often the function can be called
- If called too quickly, `time.sleep()` for the remaining interval
- Use `functools.wraps` to preserve the original function's metadata
- Also write a `retry(max_attempts, delay)` decorator that retries on any exception
- Stack both decorators on a simulated API function and demonstrate them

**Hint:** Track the last call time as a closure variable using a mutable container: `state = {"last_call": 0.0}`.

## Solution

```python
import time
import random
import functools


def rate_limit(calls_per_second):
    """
    Decorator factory: limits a function to at most calls_per_second calls per second.
    Sleeps to enforce the minimum interval between calls.
    """
    min_interval = 1.0 / calls_per_second

    def decorator(func):
        state = {"last_call": 0.0}   # mutable container as closure variable

        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            now = time.perf_counter()
            elapsed = now - state["last_call"]
            if elapsed < min_interval:
                sleep_time = min_interval - elapsed
                time.sleep(sleep_time)
            state["last_call"] = time.perf_counter()
            return func(*args, **kwargs)

        return wrapper
    return decorator


def retry(max_attempts=3, delay=0.1):
    """Decorator factory: retries a function up to max_attempts times on exception."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            last_exception = None
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    last_exception = e
                    print(f"  [{func.__name__}] Attempt {attempt}/{max_attempts} failed: {e}")
                    if attempt < max_attempts:
                        time.sleep(delay)
            raise last_exception
        return wrapper
    return decorator


# --- Simulated API function ---
call_count = [0]

@rate_limit(calls_per_second=3)
@retry(max_attempts=3, delay=0.05)
def fetch_api_data(endpoint):
    """Simulated API call that fails 40% of the time."""
    call_count[0] += 1
    if random.random() < 0.4:
        raise ConnectionError(f"Transient error on {endpoint}")
    return {"endpoint": endpoint, "data": f"result_{call_count[0]}"}


# Make 6 calls — rate limiter ensures max 3/second
print("Making 6 API calls (rate limited to 3/sec):\n")
random.seed(42)
start = time.perf_counter()

for i in range(6):
    try:
        result = fetch_api_data(f"/api/resource/{i}")
        print(f"  Success: {result}")
    except ConnectionError as e:
        print(f"  Failed after retries: {e}")

elapsed = time.perf_counter() - start
print(f"\nTotal time: {elapsed:.2f}s (6 calls at 3/sec should take ~2s)")
print(f"Function metadata preserved: {fetch_api_data.__name__}")
```

---

## Scenario 3: Functional Data Analysis Pipeline

**Context:** You have a dataset of e-commerce orders. You need to produce multiple reports using only functional tools — no explicit `for` loops.

**Your Task:**
Analyze order data using `map`, `filter`, `sorted`, `itertools.groupby`, `functools.reduce`, and `functools.partial`.

**Requirements:**
- Dataset: list of order dicts with `id`, `customer`, `amount`, `category`, `status`
- Use `filter` to get completed orders only
- Use `map` + `functools.partial` to apply a 10% discount to orders over $100
- Use `itertools.groupby` to group completed orders by category (remember to sort first)
- Use `functools.reduce` to compute the total revenue (completed orders)
- Use `sorted` with `key=` to rank customers by total spend
- No explicit `for` loops anywhere in the solution

**Hint:** `functools.partial(apply_discount, threshold=100, rate=0.10)` creates a ready-to-use discount function.

## Solution

```python
import itertools
from functools import reduce, partial
from operator import itemgetter

orders = [
    {"id": 1, "customer": "alice", "amount": 120.00, "category": "electronics", "status": "completed"},
    {"id": 2, "customer": "bob",   "amount": 45.00,  "category": "books",       "status": "completed"},
    {"id": 3, "customer": "alice", "amount": 89.00,  "category": "clothing",    "status": "cancelled"},
    {"id": 4, "customer": "carol", "amount": 250.00, "category": "electronics", "status": "completed"},
    {"id": 5, "customer": "bob",   "amount": 180.00, "category": "electronics", "status": "completed"},
    {"id": 6, "customer": "alice", "amount": 32.00,  "category": "books",       "status": "completed"},
    {"id": 7, "customer": "carol", "amount": 75.00,  "category": "clothing",    "status": "completed"},
    {"id": 8, "customer": "david", "amount": 310.00, "category": "electronics", "status": "pending"},
    {"id": 9, "customer": "bob",   "amount": 95.00,  "category": "clothing",    "status": "completed"},
    {"id": 10,"customer": "alice", "amount": 145.00, "category": "electronics", "status": "completed"},
]


def apply_discount(order, threshold, rate):
    """Return a new order dict with discount applied if amount > threshold."""
    if order["amount"] > threshold:
        discounted = {**order, "amount": order["amount"] * (1 - rate)}
        return discounted
    return order


# 1. Filter to completed orders
completed = list(filter(lambda o: o["status"] == "completed", orders))
print(f"Completed orders: {len(completed)}")

# 2. Apply 10% discount to orders over $100 using partial
discount_100 = partial(apply_discount, threshold=100, rate=0.10)
discounted_orders = list(map(discount_100, completed))

# 3. Total revenue using reduce
total_revenue = reduce(lambda acc, o: acc + o["amount"], discounted_orders, 0.0)
print(f"Total revenue (after discounts): ${total_revenue:,.2f}")

# 4. Group by category using groupby (must sort first!)
by_category = sorted(discounted_orders, key=itemgetter("category"))
print("\nRevenue by category:")
for category, group in itertools.groupby(by_category, key=itemgetter("category")):
    items = list(group)
    cat_total = reduce(lambda acc, o: acc + o["amount"], items, 0.0)
    print(f"  {category}: {len(items)} orders, ${cat_total:,.2f}")

# 5. Customer ranking by total spend
customer_ids = {o["customer"] for o in discounted_orders}
customer_totals = {
    customer: reduce(
        lambda acc, o: acc + o["amount"],
        filter(lambda o: o["customer"] == customer, discounted_orders),
        0.0
    )
    for customer in customer_ids
}
ranked = sorted(customer_totals.items(), key=itemgetter(1), reverse=True)
print("\nCustomer ranking:")
for rank, (customer, total) in enumerate(ranked, 1):
    print(f"  {rank}. {customer}: ${total:,.2f}")
```

---

## Scenario 4: Async URL Health Checker

**Context:** Your infrastructure team needs a tool to check the health of 20 internal service endpoints concurrently. Sequential checking would take too long.

**Your Task:**
Build an async URL health checker using `asyncio.gather`.

**Requirements:**
- `check_url(url)`: async coroutine that simulates an HTTP check (use `asyncio.sleep` to simulate latency). Returns `{"url": url, "status": "ok"|"timeout"|"error", "latency_ms": float}`
- 70% of URLs should return "ok", 20% "timeout", 10% "error" (use `random.choices`)
- `check_all(urls)`: runs all checks concurrently with `asyncio.gather`
- `generate_report(results)`: pure function returning a formatted summary string
- Write at least 2 pytest-style tests for `generate_report`
- Save the report to a file

**Hint:** `time.perf_counter()` before and after `await asyncio.sleep(...)` gives you latency in seconds; multiply by 1000 for milliseconds.

## Solution

```python
import asyncio
import random
import time
from pathlib import Path


async def check_url(url):
    """Simulate checking a URL's health."""
    latency_start = time.perf_counter()
    delay = random.uniform(0.05, 0.3)
    await asyncio.sleep(delay)
    latency_ms = (time.perf_counter() - latency_start) * 1000

    status = random.choices(
        ["ok", "timeout", "error"],
        weights=[70, 20, 10]
    )[0]

    return {"url": url, "status": status, "latency_ms": round(latency_ms, 2)}


async def check_all(urls):
    """Check all URLs concurrently."""
    return await asyncio.gather(*[check_url(url) for url in urls])


def generate_report(results):
    """Generate a formatted summary report string."""
    if not results:
        return "No results to report."

    total = len(results)
    status_counts = {}
    for r in results:
        status_counts[r["status"]] = status_counts.get(r["status"], 0) + 1

    ok_results = [r for r in results if r["status"] == "ok"]
    avg_latency = (sum(r["latency_ms"] for r in ok_results) / len(ok_results)
                   if ok_results else 0)

    lines = [
        "=== URL Health Report ===",
        f"Total checked: {total}",
        f"OK:            {status_counts.get('ok', 0)}",
        f"Timeout:       {status_counts.get('timeout', 0)}",
        f"Error:         {status_counts.get('error', 0)}",
        f"Avg latency (ok): {avg_latency:.1f}ms",
        "",
        "Details:",
    ]
    for r in sorted(results, key=lambda x: x["status"]):
        lines.append(f"  [{r['status'].upper():>7}] {r['url']} ({r['latency_ms']:.1f}ms)")

    return "\n".join(lines)


# --- Pytest-style tests (run with pytest) ---
def test_generate_report_empty():
    result = generate_report([])
    assert result == "No results to report."


def test_generate_report_counts():
    results = [
        {"url": "http://a.com", "status": "ok", "latency_ms": 50.0},
        {"url": "http://b.com", "status": "timeout", "latency_ms": 300.0},
        {"url": "http://c.com", "status": "ok", "latency_ms": 80.0},
    ]
    report = generate_report(results)
    assert "Total checked: 3" in report
    assert "OK:            2" in report
    assert "Timeout:       1" in report


# --- Main ---
async def main():
    urls = [f"http://service-{i}.internal/health" for i in range(1, 21)]

    random.seed(99)
    start = time.perf_counter()
    results = await check_all(urls)
    elapsed = time.perf_counter() - start

    report = generate_report(results)
    print(report)
    print(f"\nChecked {len(urls)} URLs in {elapsed:.2f}s (sequential would take ~{len(urls) * 0.175:.1f}s)")

    report_path = Path("url_report.txt")
    report_path.write_text(report, encoding="utf-8")
    print(f"Report saved to {report_path}")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Scenario 5: Context Manager + Decorator Toolkit

**Context:** Your team needs a small set of reusable infrastructure tools: a caching decorator, a timing context manager, and a transaction-like context manager that rolls back changes on failure.

**Your Task:**
Build three production-quality tools and demonstrate them together.

**Requirements:**
- `cache` decorator: memoizes return values by argument tuple, prints cache hit/miss
- `@contextmanager` named `timer(label)`: prints elapsed time after the block
- `rollback_on_error(original)`: context manager that takes a dict, yields a copy, and merges changes back only if no exception occurs
- Demonstrate: use `cache` on a slow Fibonacci function, `timer` to benchmark it, and `rollback_on_error` to show atomic dict updates

**Hint:** `dict.copy()` creates a shallow copy. In `__exit__`, check `exc_type is None` to know if an exception occurred.

## Solution

```python
import time
import functools
from contextlib import contextmanager


def cache(func):
    """Memoization decorator: caches results by argument tuple."""
    store = {}

    @functools.wraps(func)
    def wrapper(*args):
        if args in store:
            return store[args]
        result = func(*args)
        store[args] = result
        return result

    wrapper.cache_info = lambda: f"Cache size: {len(store)}"
    return wrapper


@contextmanager
def timer(label):
    """Context manager: prints elapsed time for the enclosed block."""
    start = time.perf_counter()
    try:
        yield
    finally:
        elapsed = time.perf_counter() - start
        print(f"[{label}] {elapsed*1000:.2f}ms")


class rollback_on_error:
    """
    Context manager: yields a working copy of a dict.
    Merges changes back only if no exception occurred.
    """
    def __init__(self, original):
        self._original = original

    def __enter__(self):
        self._working = self._original.copy()
        return self._working

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is None:
            # No exception: commit changes
            self._original.clear()
            self._original.update(self._working)
        # else: discard working copy (original unchanged)
        return False   # don't suppress exceptions


# --- Demo 1: Slow Fibonacci without cache ---
def fib_slow(n):
    if n <= 1:
        return n
    return fib_slow(n - 1) + fib_slow(n - 2)


@cache
def fib_fast(n):
    if n <= 1:
        return n
    return fib_fast(n - 1) + fib_fast(n - 2)


print("=== Fibonacci benchmark ===")
with timer("fib_slow(30)"):
    result = fib_slow(30)
    print(f"  fib(30) = {result}")

with timer("fib_fast(30) — first call"):
    result = fib_fast(30)
    print(f"  fib(30) = {result}")

with timer("fib_fast(30) — cached"):
    result = fib_fast(30)
    print(f"  fib(30) = {result}")

print(fib_fast.cache_info())

# --- Demo 2: rollback_on_error ---
print("\n=== rollback_on_error demo ===")
user_profile = {"name": "Alice", "email": "alice@example.com", "role": "user"}
print(f"Before: {user_profile}")

# Successful update
with rollback_on_error(user_profile) as profile:
    profile["role"] = "admin"
    profile["verified"] = True
print(f"After success: {user_profile}")

# Failed update — rolled back
try:
    with rollback_on_error(user_profile) as profile:
        profile["role"] = "superuser"
        profile["name"] = "CORRUPTED"
        raise RuntimeError("Simulated mid-update failure")
except RuntimeError:
    pass
print(f"After failure (rolled back): {user_profile}")
```
