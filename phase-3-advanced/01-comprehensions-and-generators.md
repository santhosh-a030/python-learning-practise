# 01: Comprehensions & Generators

## Overview

Comprehensions are a concise, readable way to create lists, dicts, and sets from other iterables. Generators are a powerful mechanism for lazy evaluation — they produce values one at a time on demand, which is crucial for memory efficiency when working with large datasets. These are among the most distinctively "Pythonic" features of the language.

## Key Concepts

- **List comprehension**: `[expr for item in iterable if condition]`
- **Dict/set comprehensions**: same syntax with `{}` instead of `[]`
- **Generator expressions**: like list comprehensions but with `()` — lazy, produces one item at a time
- **`yield`** turns a function into a generator — execution pauses at each `yield`
- Generators are memory-efficient: they don't build the whole sequence in memory
- `next()`, `for` loops, and `list()` consume generator values

## Explanation

### List Comprehensions

The classic Python idiom for building lists:

```python
# Basic form
squares = [x**2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# With filter condition
even_squares = [x**2 for x in range(10) if x % 2 == 0]
# [0, 4, 16, 36, 64]

# Transformation
words = ["hello", "world", "python"]
upper = [w.upper() for w in words]
# ["HELLO", "WORLD", "PYTHON"]

# Nested loops (matrix flatten)
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flat = [n for row in matrix for n in row]
# [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

The mental model: `[what_to_keep for each_item in collection if optional_condition]`

### Dict and Set Comprehensions

```python
# Dict comprehension
squares_dict = {x: x**2 for x in range(6)}
# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# Invert a dictionary
original = {"a": 1, "b": 2, "c": 3}
inverted = {v: k for k, v in original.items()}
# {1: "a", 2: "b", 3: "c"}

# Set comprehension (unique values)
text = "hello world"
unique_chars = {c for c in text if c != " "}
# {"h", "e", "l", "o", "w", "r", "d"}
```

### When NOT to Use Comprehensions

Comprehensions should be readable. If they get complex, use a regular loop:

```python
# Too complex — hard to read
result = [f(x) for x in data if g(x) and h(x) and x not in seen]

# Better as a loop
result = []
for x in data:
    if g(x) and h(x) and x not in seen:
        result.append(f(x))
```

### Generator Expressions

Identical syntax to list comprehensions, but with `()`. They're lazy — values are computed on demand:

```python
# List comprehension — builds entire list in memory immediately
squares_list = [x**2 for x in range(1_000_000)]   # uses ~8MB

# Generator expression — computes values one at a time
squares_gen = (x**2 for x in range(1_000_000))    # uses ~100 bytes

# Consume with next()
gen = (x**2 for x in range(5))
next(gen)   # 0
next(gen)   # 1
next(gen)   # 4

# Or with a for loop
for value in (x**2 for x in range(5)):
    print(value)

# Pass directly to functions that accept iterables
total = sum(x**2 for x in range(1000))   # no extra [] needed
```

### Generator Functions (using `yield`)

A function with `yield` becomes a generator. Each call to `next()` runs until the next `yield`:

```python
def countdown(n):
    print("Starting countdown")
    while n > 0:
        yield n         # pause here, return n
        n -= 1          # resume here on next call
    print("Done")

gen = countdown(3)
print(next(gen))    # "Starting countdown" then 3
print(next(gen))    # 2
print(next(gen))    # 1
# next(gen) would now raise StopIteration

# Usually consume with for
for n in countdown(3):
    print(n)        # 3, 2, 1
```

### Practical Generator Patterns

```python
def read_large_file(path):
    """Read a file line by line without loading all of it into memory."""
    with open(path, "r") as f:
        for line in f:
            yield line.strip()

def infinite_counter(start=0):
    """Generate an infinite sequence of integers."""
    n = start
    while True:
        yield n
        n += 1

def take(n, iterable):
    """Take the first n items from any iterable."""
    for i, item in enumerate(iterable):
        if i >= n:
            break
        yield item

# Get first 5 from infinite counter
first_five = list(take(5, infinite_counter(10)))
# [10, 11, 12, 13, 14]
```

### `yield from`

Delegate to another generator (Python 3.3+):

```python
def chain(*iterables):
    for it in iterables:
        yield from it   # equivalent to: for item in it: yield item

list(chain([1, 2], [3, 4], [5]))   # [1, 2, 3, 4, 5]
```

## Example

```python
# comprehensions_generators.py — practical applications

from pathlib import Path

# --- Data processing pipeline ---
employees = [
    {"name": "Alice", "dept": "Engineering", "salary": 95000, "years": 5},
    {"name": "Bob", "dept": "Marketing", "salary": 72000, "years": 3},
    {"name": "Carol", "dept": "Engineering", "salary": 110000, "years": 8},
    {"name": "David", "dept": "HR", "salary": 68000, "years": 2},
    {"name": "Eve", "dept": "Engineering", "salary": 88000, "years": 4},
]

# Who in Engineering earns over $90k?
senior_engineers = [
    e["name"]
    for e in employees
    if e["dept"] == "Engineering" and e["salary"] > 90000
]
print("Senior engineers:", senior_engineers)

# Average salary by department
depts = {e["dept"] for e in employees}
avg_by_dept = {
    dept: sum(e["salary"] for e in employees if e["dept"] == dept)
           / sum(1 for e in employees if e["dept"] == dept)
    for dept in depts
}
for dept, avg in sorted(avg_by_dept.items()):
    print(f"  {dept}: ${avg:,.0f}")

# --- Generator for processing large CSV-like data ---
def parse_csv_lines(lines):
    """Parse CSV text lines into dicts (generator)."""
    headers = None
    for line in lines:
        line = line.strip()
        if not line:
            continue
        values = line.split(",")
        if headers is None:
            headers = values
        else:
            yield dict(zip(headers, values))

csv_text = """name,age,city
Alice,30,NYC
Bob,25,LA
Carol,35,Chicago
""".strip().split("\n")

for row in parse_csv_lines(csv_text):
    print(row)

# --- Memory-efficient number crunching ---
# Sum of squares of even numbers up to 10_000_000
# Generator never builds the full list in memory
result = sum(x**2 for x in range(10_000_001) if x % 2 == 0)
print(f"\nSum of even squares to 10M: {result:,}")

# --- Fibonacci generator ---
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
first_10 = [next(fib) for _ in range(10)]
print(f"\nFirst 10 Fibonacci: {first_10}")
```

## Exercise

**Build a data pipeline with generators.**

Create `pipeline.py` that processes a large (simulated) dataset of log entries:

1. `generate_logs(n)` — a generator that yields `n` simulated log entry strings in the format `"YYYY-MM-DD LEVEL message"` (use random choices for level from `["INFO", "WARNING", "ERROR"]` and random messages)
2. `filter_by_level(logs, level)` — a generator that filters to only entries matching the given level
3. `parse_log(log_string)` — returns a dict with `"date"`, `"level"`, `"message"` keys
4. `count_by_level(logs)` — consumes a log iterable and returns a dict of `{level: count}`

Write a main block that:
- Generates 10,000 log entries using your generator
- Uses a **single pass** (no storing all logs in memory) to:
  - Count entries by level
  - Collect just the first 5 ERROR messages
- Print both results

**Key constraint:** Do not call `list()` on the entire log stream — keep it as a generator pipeline.

**Hint:** `itertools.islice(gen, n)` takes the first `n` items from a generator without consuming the rest.

## What's Next

With comprehensions and generators mastered, the next topic digs into decorators and context managers — two powerful patterns for wrapping and augmenting functions and resources.
