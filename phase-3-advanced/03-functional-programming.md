# 03: Functional Programming

## Overview

Functional programming treats computation as the evaluation of functions, avoiding shared state and mutable data. Python isn't a purely functional language, but it supports functional style through lambda expressions, `map`/`filter`/`reduce`, and the `itertools` and `functools` standard library modules. These tools can make data transformation pipelines concise and expressive — when used judiciously.

## Key Concepts

- `lambda` creates small anonymous functions inline
- `map(func, iterable)` applies a function to every element
- `filter(func, iterable)` keeps only elements where func returns True
- `sorted()` and `max()/min()` accept a `key` function
- `functools.reduce()` folds a sequence into a single value
- `itertools` provides powerful, lazy combinatoric and sequence tools
- `functools.partial` creates a new function with some arguments pre-filled

## Explanation

### lambda

A lambda is a small, anonymous, single-expression function:

```python
square = lambda x: x**2
square(5)   # 25

# Common use: as a key function
people = [("Alice", 30), ("Bob", 25), ("Carol", 35)]
sorted(people, key=lambda p: p[1])   # sort by age
# [("Bob", 25), ("Alice", 30), ("Carol", 35)]

# In practice, prefer named functions for anything complex
# lambda is best for simple, throwaway key functions
```

### map and filter

```python
numbers = [1, 2, 3, 4, 5]

# map — apply function to each element (returns an iterator)
squares = list(map(lambda x: x**2, numbers))
# [1, 4, 9, 16, 25]

# filter — keep elements where function returns True
evens = list(filter(lambda x: x % 2 == 0, numbers))
# [2, 4]

# In modern Python, comprehensions are usually preferred:
squares = [x**2 for x in numbers]          # clearer than map
evens = [x for x in numbers if x % 2 == 0]  # clearer than filter
```

**When to use map/filter vs comprehensions:** Comprehensions are more readable for most cases. Use `map`/`filter` when you already have a named function: `map(str, numbers)` is cleaner than `[str(n) for n in numbers]`.

### sorted, max, min with key

```python
words = ["banana", "apple", "fig", "cherry"]

sorted(words, key=len)                     # by length
sorted(words, key=str.lower)              # case-insensitive
sorted(words, key=lambda w: w[-1])        # by last letter

max(words, key=len)    # "banana"
min(words, key=len)    # "fig"

# Sort dicts
employees = [
    {"name": "Alice", "salary": 95000},
    {"name": "Bob", "salary": 72000},
]
sorted(employees, key=lambda e: e["salary"], reverse=True)
```

### functools.reduce

Folds a sequence into a single accumulated value:

```python
from functools import reduce

# reduce(func, iterable, initial)
# func receives (accumulator, current_item)

product = reduce(lambda acc, x: acc * x, [1, 2, 3, 4, 5])  # 120
total = reduce(lambda acc, x: acc + x, [1, 2, 3, 4, 5], 0)  # 15

# In practice, sum() and math.prod() are preferred for simple cases
import math
math.prod([1, 2, 3, 4, 5])   # 120
sum([1, 2, 3, 4, 5])         # 15
```

### functools.partial

Pre-fill some arguments of a function:

```python
from functools import partial

def power(base, exponent):
    return base ** exponent

square = partial(power, exponent=2)
cube = partial(power, exponent=3)

square(5)   # 25
cube(3)     # 27

# Practical use: adapting a function's signature
import json
pretty_json = partial(json.dumps, indent=2, sort_keys=True)
pretty_json({"b": 2, "a": 1})
```

### itertools — The Iterator Toolbox

`itertools` provides composable, memory-efficient iteration tools:

```python
import itertools

# chain — combine multiple iterables into one
list(itertools.chain([1, 2], [3, 4], [5]))
# [1, 2, 3, 4, 5]

# islice — take a slice without building the full sequence
list(itertools.islice(range(1000000), 5))   # [0, 1, 2, 3, 4]

# count — infinite counter
counter = itertools.count(10, step=2)   # 10, 12, 14, ...

# cycle — repeat a sequence infinitely
colors = itertools.cycle(["red", "green", "blue"])

# repeat — repeat a value n times
list(itertools.repeat(0, 5))   # [0, 0, 0, 0, 0]

# groupby — group consecutive elements by key
data = [("A", 1), ("A", 2), ("B", 3), ("B", 4), ("A", 5)]
for key, group in itertools.groupby(data, key=lambda x: x[0]):
    print(key, list(group))
# A [('A', 1), ('A', 2)]
# B [('B', 3), ('B', 4)]
# A [('A', 5)]    ← note: only groups CONSECUTIVE same-key items

# product — cartesian product
list(itertools.product([1, 2], ["a", "b"]))
# [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]

# combinations and permutations
list(itertools.combinations([1, 2, 3], 2))
# [(1, 2), (1, 3), (2, 3)]

list(itertools.permutations([1, 2, 3], 2))
# [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]

# accumulate — running totals
list(itertools.accumulate([1, 2, 3, 4, 5]))
# [1, 3, 6, 10, 15]
```

### operator module

The `operator` module provides function equivalents of operators, useful as key functions:

```python
import operator

operator.add(2, 3)        # 5, same as 2 + 3
operator.itemgetter(1)    # function that gets index 1
operator.attrgetter("name")  # function that gets .name attribute

# Example
from operator import itemgetter, attrgetter
sorted(employees, key=itemgetter("salary"))   # cleaner than lambda
```

## Example

```python
# functional_programming.py — building data pipelines

import itertools
from functools import reduce, partial
from operator import itemgetter

# --- Dataset ---
transactions = [
    {"id": 1, "user": "alice", "amount": 120.50, "category": "food", "status": "completed"},
    {"id": 2, "user": "bob",   "amount": 45.00,  "category": "transport", "status": "completed"},
    {"id": 3, "user": "alice", "amount": 89.99,  "category": "shopping", "status": "failed"},
    {"id": 4, "user": "carol", "amount": 234.00, "category": "food", "status": "completed"},
    {"id": 5, "user": "bob",   "amount": 12.50,  "category": "food", "status": "completed"},
    {"id": 6, "user": "alice", "amount": 560.00, "category": "travel", "status": "completed"},
    {"id": 7, "user": "carol", "amount": 78.00,  "category": "shopping", "status": "pending"},
]

# --- Functional pipeline ---
# Get total spend per user (completed transactions only)
completed = filter(lambda t: t["status"] == "completed", transactions)
amounts = [(t["user"], t["amount"]) for t in completed]

# Group by user and sum
by_user = {}
for user, amount in amounts:
    by_user[user] = by_user.get(user, 0) + amount

print("Total spend by user:")
for user, total in sorted(by_user.items(), key=itemgetter(1), reverse=True):
    print(f"  {user}: ${total:.2f}")

# --- itertools.groupby: category breakdown ---
# Note: groupby requires sorted input!
sorted_by_cat = sorted(
    filter(lambda t: t["status"] == "completed", transactions),
    key=itemgetter("category")
)

print("\nCompleted transactions by category:")
for category, group in itertools.groupby(sorted_by_cat, key=itemgetter("category")):
    items = list(group)
    total = sum(t["amount"] for t in items)
    print(f"  {category}: {len(items)} transactions, ${total:.2f} total")

# --- partial: reusable formatters ---
format_currency = partial("{:>{width},.2f}".format, width=12)
format_percent = partial("{:.{decimals}%}".format, decimals=1)

print("\nFormatted amounts:")
for amount in [1234.5, 99.9, 10000.0]:
    print(f"  ${format_currency(amount)}")

# --- itertools.accumulate: running balance ---
transactions_ordered = sorted(transactions, key=itemgetter("id"))
amounts_signed = [
    t["amount"] if t["status"] == "completed" else 0
    for t in transactions_ordered
]

print("\nRunning balance:")
running = list(itertools.accumulate(amounts_signed))
for t, balance in zip(transactions_ordered, running):
    print(f"  #{t['id']} {t['user']:6} +${t['amount']:7.2f} -> balance: ${balance:.2f}")
```

## Exercise

**Build a functional data analysis pipeline.**

Create `analysis.py` with a dataset of 20+ student records (generate them with random or hardcode them), each with `name`, `grade` (0-100), `subject`, and `year` (1-4).

Using only functional tools (`map`, `filter`, `sorted`, `reduce`, `itertools`, `partial`, comprehensions), implement:

1. `top_students(records, n=5)` — returns the top N students by grade
2. `grade_distribution(records)` — returns a dict of `{"A": count, "B": count, ...}` (A=90-100, B=80-89, C=70-79, D=60-69, F=<60)
3. `subject_averages(records)` — returns a dict of `{subject: average_grade}` sorted by average descending
4. `failing_by_year(records)` — returns a dict of `{year: [names]}` for students below 60

Implement all logic without using explicit `for` loops — use functional tools only. (Comprehensions are allowed.)

**Hint:** For grouping without `defaultdict`, use `itertools.groupby` after sorting. For grade buckets, `map` with a helper function that returns the letter grade.

## What's Next

The final topic covers concurrency (asyncio, threading) and Python best practices — code style, testing, and setting yourself up for continued learning.
