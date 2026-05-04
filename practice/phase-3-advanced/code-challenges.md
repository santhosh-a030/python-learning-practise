# Code Challenges: Python — Phase 3 (Advanced)

---

## Challenge 1 (Level 1): Comprehension Transformations

**Problem:**
Rewrite the following loops as comprehensions (list, dict, or set as appropriate). Each should be a single expression.

```python
# A: squares of odd numbers from 1 to 20
result_a = []
for x in range(1, 21):
    if x % 2 != 0:
        result_a.append(x**2)

# B: invert a dictionary
original = {"a": 1, "b": 2, "c": 3}
inverted = {}
for k, v in original.items():
    inverted[v] = k

# C: unique lengths of words in a sentence
sentence = "the quick brown fox jumps over the lazy dog"
lengths = set()
for word in sentence.split():
    lengths.add(len(word))

# D: flatten a matrix
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = []
for row in matrix:
    for n in row:
        flat.append(n)
```

## Solution

```python
# A: list comprehension with filter
result_a = [x**2 for x in range(1, 21) if x % 2 != 0]
print(result_a)
# [1, 9, 25, 49, 81, 121, 169, 225, 289, 361]

# B: dict comprehension — invert
original = {"a": 1, "b": 2, "c": 3}
inverted = {v: k for k, v in original.items()}
print(inverted)
# {1: 'a', 2: 'b', 3: 'c'}

# C: set comprehension
sentence = "the quick brown fox jumps over the lazy dog"
lengths = {len(word) for word in sentence.split()}
print(sorted(lengths))
# [2, 3, 4, 5]

# D: nested comprehension (flatten)
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = [n for row in matrix for n in row]
print(flat)
# [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

**Key Takeaway:** The nested comprehension reads left-to-right in the same order as the nested loops: `for row in matrix` is the outer loop, `for n in row` is the inner loop.

---

## Challenge 2 (Level 1): Fibonacci Generator

**Problem:**
Write a generator function `fibonacci()` that yields the infinite Fibonacci sequence (0, 1, 1, 2, 3, 5, 8, ...). Then write a function `fib_up_to(limit)` that collects terms up to (and including) `limit`. Use `itertools.takewhile` for the collection.

**Starter Code:**
```python
import itertools

def fibonacci():
    pass

def fib_up_to(limit):
    pass

print(fib_up_to(100))   # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
print(fib_up_to(1))     # [0, 1, 1]
```

## Solution

```python
import itertools


def fibonacci():
    """Infinite Fibonacci sequence generator."""
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b


def fib_up_to(limit):
    """Return Fibonacci numbers up to and including limit."""
    return list(itertools.takewhile(lambda x: x <= limit, fibonacci()))


print(fib_up_to(100))   # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89]
print(fib_up_to(1))     # [0, 1, 1]
print(fib_up_to(0))     # [0]

# Also: get the 20th Fibonacci number
import itertools
gen = fibonacci()
fib_20 = next(itertools.islice(gen, 20, None))
print(f"20th Fibonacci number: {fib_20}")   # 6765
```

**Key Takeaway:** `itertools.takewhile(predicate, iterable)` consumes from a (possibly infinite) iterable until the predicate returns False — exactly what you need with infinite generators.

---

## Challenge 3 (Level 2): Memoization Decorator with Cache Statistics

**Problem:**
Write a `memoize` decorator that:
1. Caches function results by argument tuple
2. Tracks `hits` (cache returned), `misses` (computed fresh), and `total_calls`
3. Exposes these stats via a `.cache_stats()` method on the wrapper
4. Has a `max_size` parameter — when the cache reaches `max_size`, stop caching new results (but still use cached ones)

**Starter Code:**
```python
import functools

def memoize(max_size=None):
    pass

@memoize(max_size=5)
def expensive(n):
    """Simulate an expensive computation."""
    return n ** 3

# Make some calls
for i in [1, 2, 3, 1, 2, 4, 5, 6, 1]:
    expensive(i)

print(expensive.cache_stats())
```

**Expected Output (something like):**
```
{'hits': 3, 'misses': 6, 'total_calls': 9, 'cache_size': 5}
```

## Solution

```python
import functools


def memoize(max_size=None):
    """
    Decorator factory: memoize with optional max cache size and stats tracking.
    """
    def decorator(func):
        cache = {}
        stats = {"hits": 0, "misses": 0}

        @functools.wraps(func)
        def wrapper(*args):
            stats["hits"] + stats["misses"]  # just referencing

            if args in cache:
                stats["hits"] += 1
                return cache[args]

            stats["misses"] += 1
            result = func(*args)

            if max_size is None or len(cache) < max_size:
                cache[args] = result

            return result

        def cache_stats():
            return {
                "hits": stats["hits"],
                "misses": stats["misses"],
                "total_calls": stats["hits"] + stats["misses"],
                "cache_size": len(cache),
            }

        wrapper.cache_stats = cache_stats
        return wrapper
    return decorator


@memoize(max_size=5)
def expensive(n):
    """Simulate an expensive computation."""
    return n ** 3


# Make calls — 1, 2, 3 computed fresh; 1, 2 are cache hits; 4, 5, 6 computed (cache full after 5)
for i in [1, 2, 3, 1, 2, 4, 5, 6, 1]:
    result = expensive(i)

print(expensive.cache_stats())
# {'hits': 3, 'misses': 6, 'total_calls': 9, 'cache_size': 5}
```

**Key Takeaway:** Adding methods to the wrapper function (`wrapper.cache_stats = cache_stats`) is how the standard library's `functools.lru_cache` exposes its `.cache_info()`. Functions are objects and can have attributes.

---

## Challenge 4 (Level 2): Data Pipeline with itertools

**Problem:**
You have a stream of sales events. Using `itertools` tools (no explicit `for` loops), produce:
1. A running total of revenue using `itertools.accumulate`
2. Groups of consecutive same-day sales using `itertools.groupby`
3. All possible pairs of products that were sold together (same day) using `itertools.combinations`

**Dataset:**
```python
sales = [
    {"day": 1, "product": "A", "amount": 100},
    {"day": 1, "product": "B", "amount": 150},
    {"day": 1, "product": "C", "amount": 80},
    {"day": 2, "product": "A", "amount": 120},
    {"day": 2, "product": "D", "amount": 200},
    {"day": 3, "product": "B", "amount": 90},
    {"day": 3, "product": "C", "amount": 110},
    {"day": 3, "product": "E", "amount": 95},
]
```

## Solution

```python
import itertools
from operator import itemgetter

sales = [
    {"day": 1, "product": "A", "amount": 100},
    {"day": 1, "product": "B", "amount": 150},
    {"day": 1, "product": "C", "amount": 80},
    {"day": 2, "product": "A", "amount": 120},
    {"day": 2, "product": "D", "amount": 200},
    {"day": 3, "product": "B", "amount": 90},
    {"day": 3, "product": "C", "amount": 110},
    {"day": 3, "product": "E", "amount": 95},
]

# 1. Running total using accumulate
amounts = [s["amount"] for s in sales]
running_totals = list(itertools.accumulate(amounts))
print("Running totals:")
for sale, total in zip(sales, running_totals):
    print(f"  Day {sale['day']} {sale['product']}: +${sale['amount']} -> ${total}")

# 2. Group by day using groupby (data is already sorted by day)
print("\nSales by day:")
for day, group in itertools.groupby(sales, key=itemgetter("day")):
    day_sales = list(group)
    day_total = sum(s["amount"] for s in day_sales)
    products = [s["product"] for s in day_sales]
    print(f"  Day {day}: {products}, total=${day_total}")

# 3. Product pairs sold on the same day using combinations
print("\nProduct pairs sold together:")
seen_pairs = set()
for day, group in itertools.groupby(sales, key=itemgetter("day")):
    products = [s["product"] for s in group]
    for pair in itertools.combinations(sorted(products), 2):
        if pair not in seen_pairs:
            seen_pairs.add(pair)
            print(f"  Day {day}: {pair[0]} + {pair[1]}")
```

**Key Takeaway:** `itertools.combinations(items, 2)` generates all unique pairs without repetition — far cleaner than a nested loop with an index guard. Each `itertools` function is a building block; they compose naturally.

---

## Challenge 5 (Level 3): Async + Functional Pipeline

**Problem:**
Combine `asyncio` and functional programming to build a concurrent data processing pipeline. Simulate fetching data from multiple "microservices" concurrently, then process the combined results using functional tools.

**Requirements:**
- `fetch_prices(product_id)`: async coroutine, simulates fetching a product's price (use `asyncio.sleep(0.1)`, return a dict)
- `fetch_inventory(product_id)`: async coroutine, simulates fetching stock levels
- `fetch_product(product_id)`: async coroutine that runs both above **concurrently** with `asyncio.gather`
- `main()`: fetches 10 products concurrently, then uses functional tools to:
  - Filter to in-stock products (inventory > 0)
  - Sort by value (price * inventory) descending
  - Use `functools.reduce` to find total portfolio value
  - Print a formatted report

## Solution

```python
import asyncio
import random
from functools import reduce


async def fetch_prices(product_id):
    """Simulate fetching price data from a pricing service."""
    await asyncio.sleep(0.1)
    return {"product_id": product_id, "price": round(random.uniform(5.0, 500.0), 2)}


async def fetch_inventory(product_id):
    """Simulate fetching inventory from a warehouse service."""
    await asyncio.sleep(0.1)
    return {"product_id": product_id, "stock": random.randint(0, 100)}


async def fetch_product(product_id):
    """Fetch price and inventory concurrently and combine into one dict."""
    price_data, inventory_data = await asyncio.gather(
        fetch_prices(product_id),
        fetch_inventory(product_id)
    )
    return {
        "product_id": product_id,
        "name": f"Product-{product_id:02d}",
        "price": price_data["price"],
        "stock": inventory_data["stock"],
        "value": price_data["price"] * inventory_data["stock"],
    }


async def main():
    random.seed(77)

    # Fetch all 10 products concurrently
    products = await asyncio.gather(*[fetch_product(i) for i in range(1, 11)])

    # --- Functional processing ---
    # Filter: in-stock only
    in_stock = list(filter(lambda p: p["stock"] > 0, products))

    # Sort: by value descending
    ranked = sorted(in_stock, key=lambda p: p["value"], reverse=True)

    # Reduce: total portfolio value
    total_value = reduce(lambda acc, p: acc + p["value"], in_stock, 0.0)

    # Report
    print(f"{'Rank':<5} {'Name':<15} {'Price':>8} {'Stock':>6} {'Value':>10}")
    print("-" * 48)
    for rank, p in enumerate(ranked, 1):
        print(f"{rank:<5} {p['name']:<15} ${p['price']:>7.2f} {p['stock']:>6} ${p['value']:>9.2f}")

    print(f"\nIn-stock products: {len(in_stock)} / {len(products)}")
    print(f"Total portfolio value: ${total_value:,.2f}")

    out_of_stock = [p["name"] for p in products if p["stock"] == 0]
    if out_of_stock:
        print(f"Out of stock: {', '.join(out_of_stock)}")


asyncio.run(main())
```

**Key Takeaway:** `asyncio.gather(fetch_prices(id), fetch_inventory(id))` runs both I/O operations at the same time. For 10 products each needing two 0.1s fetches, sequential execution would take 2 seconds; concurrent execution takes ~0.1s.

---

## Challenge 6 (Level 3): Full Toolkit — Generator + Decorator + Context Manager

**Problem:**
Build a data processing system that uses all three advanced patterns together:

1. A `@validate_input` decorator that checks that all function arguments are positive numbers, raising `ValueError` if not
2. A `@contextmanager` called `batch_writer(path)` that accumulates written lines and flushes them to a file atomically at the end of the block (if no exception occurred)
3. A generator function `sliding_window(iterable, n)` that yields overlapping windows of size `n` as tuples
4. Combine all three: use `sliding_window` to compute moving averages of a dataset, `@validate_input` to guard the moving average function, and `batch_writer` to write results to a file

## Solution

```python
import functools
from contextlib import contextmanager
from pathlib import Path
import itertools


def validate_input(func):
    """Decorator: raises ValueError if any argument is not a positive number."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        all_args = list(args) + list(kwargs.values())
        for arg in all_args:
            if isinstance(arg, (int, float)) and not isinstance(arg, bool):
                if arg <= 0:
                    raise ValueError(
                        f"{func.__name__}: all numeric arguments must be positive, got {arg}"
                    )
        return func(*args, **kwargs)
    return wrapper


@contextmanager
def batch_writer(path):
    """
    Context manager: accumulates lines and writes them atomically on success.
    On exception, nothing is written.
    """
    lines = []

    class Writer:
        def write(self, line):
            lines.append(line)

    writer = Writer()
    try:
        yield writer
        # Success: flush all lines to file
        Path(path).write_text("\n".join(lines), encoding="utf-8")
        print(f"Wrote {len(lines)} lines to {path}")
    except Exception:
        print(f"Exception occurred — nothing written to {path}")
        raise


def sliding_window(iterable, n):
    """Yield overlapping windows of size n as tuples."""
    it = iter(iterable)
    window = tuple(itertools.islice(it, n))
    if len(window) == n:
        yield window
    for item in it:
        window = window[1:] + (item,)
        yield window


@validate_input
def moving_average(window_size, *values):
    """Compute moving average. All args must be positive."""
    data = list(values)
    results = []
    for window in sliding_window(data, int(window_size)):
        results.append(sum(window) / len(window))
    return results


# --- Demo ---
data = [14.5, 17.2, 15.8, 22.1, 19.4, 16.7, 24.3, 21.0, 18.5, 20.8]

print("Sliding windows (size 3):")
for w in sliding_window(data, 3):
    print(f"  {w}")

averages = moving_average(3, *data)
print(f"\nMoving averages: {[round(a, 2) for a in averages]}")

# Write results using batch_writer
with batch_writer("moving_avg_results.txt") as w:
    w.write("Moving Average Analysis (window=3)")
    w.write("=" * 35)
    for i, (window, avg) in enumerate(zip(sliding_window(data, 3), averages)):
        w.write(f"Window {i+1}: {window} -> avg={avg:.2f}")

# Demonstrate rollback on error
print("\nDemonstrating batch_writer rollback:")
try:
    with batch_writer("should_not_exist.txt") as w:
        w.write("This line...")
        raise RuntimeError("Something went wrong")
except RuntimeError:
    pass

print(f"File exists: {Path('should_not_exist.txt').exists()}")  # False

# Demonstrate validate_input
try:
    moving_average(3, 10, -5, 20)
except ValueError as e:
    print(f"\nValidation caught: {e}")
```

**Key Takeaway:** The three patterns complement each other cleanly — decorators guard function inputs, context managers manage resources and side effects, and generators produce lazy sequences. Real Python applications are built from exactly this kind of composable, single-responsibility toolkit.
