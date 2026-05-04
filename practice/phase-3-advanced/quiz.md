# Quiz: Python — Phase 3 (Advanced)

---

## Q1: What is the difference between a list comprehension and a generator expression?

Syntactically, a list comprehension uses `[]` and a generator expression uses `()`. The difference is fundamental:

- **List comprehension** `[x**2 for x in range(1000)]`: builds the **entire list in memory immediately**. You get a `list` object with all values computed upfront.
- **Generator expression** `(x**2 for x in range(1000))`: creates a **generator object** that computes values **lazily**, one at a time, only when asked.

```python
squares_list = [x**2 for x in range(1_000_000)]  # ~8MB in memory
squares_gen  = (x**2 for x in range(1_000_000))  # ~100 bytes
```

Use a generator when: you only need to iterate once, you might not need all values, or the full collection would be too large for memory. Use a list when: you need random access, you'll iterate multiple times, or you need `len()`.

`sum(x**2 for x in range(1000))` — note: when a generator is the sole argument to a function, you can drop the extra parentheses.

---

## Q2: What does `yield` do? How does it differ from `return`?

`yield` pauses function execution and sends a value to the caller. The function's local state is preserved — the next call to `next()` resumes from the line after `yield`.

`return` ends the function entirely, discarding all local state.

```python
def gen():
    print("A")
    yield 1       # pauses here, returns 1 to caller
    print("B")
    yield 2       # pauses here on next call
    print("C")
    # function ends — raises StopIteration

g = gen()
next(g)   # prints "A", returns 1
next(g)   # prints "B", returns 2
next(g)   # prints "C", raises StopIteration
```

A function containing `yield` becomes a **generator function** — calling it returns a generator object rather than executing the body. The body only runs as `next()` is called.

---

## Q3: What is a decorator? What does `@functools.wraps` do?

A decorator is a function that takes a function and returns a modified version of it. `@decorator` syntax is shorthand for `func = decorator(func)`.

```python
def my_decorator(func):
    def wrapper(*args, **kwargs):
        print("before")
        result = func(*args, **kwargs)
        print("after")
        return result
    return wrapper

@my_decorator
def greet(name):
    """Greet someone."""
    print(f"Hello, {name}")
```

Without `@functools.wraps(func)` on the wrapper, the decorated function loses its identity:

```python
greet.__name__   # "wrapper" — wrong!
greet.__doc__    # None — docstring lost!
```

With `@functools.wraps(func)`:

```python
def my_decorator(func):
    @functools.wraps(func)     # copies __name__, __doc__, __module__, etc.
    def wrapper(*args, **kwargs):
        ...
    return wrapper
```

`greet.__name__` → `"greet"`, `greet.__doc__` → `"Greet someone."`. Always use `functools.wraps` in decorators.

---

## Q4: What is a closure?

A closure is a function that **captures variables from its enclosing scope** — even after the enclosing function has returned.

```python
def make_multiplier(n):
    def multiplier(x):
        return x * n   # 'n' is captured from make_multiplier's scope
    return multiplier

double = make_multiplier(2)
triple = make_multiplier(3)

double(5)   # 10 — 'n' is 2, captured in the closure
triple(5)   # 15 — 'n' is 3, a different closure
```

Closures are what make decorators and factory functions work. The `wrapper` function inside a decorator closes over `func`, keeping a reference to the original function even after the decorator has returned.

---

## Q5: What is `@contextmanager` and how does it work with `yield`?

`@contextmanager` from `contextlib` lets you write a context manager as a generator function. The code before `yield` is the `__enter__` logic; the code after (in a `finally`) is the `__exit__` logic.

```python
from contextlib import contextmanager

@contextmanager
def managed_resource():
    print("Acquiring")
    resource = acquire()
    try:
        yield resource    # the 'with' block runs here; resource is bound to 'as' var
    finally:
        release(resource) # always runs, even if an exception occurred
        print("Released")
```

The `try/finally` pattern is essential — without it, an exception inside the `with` block would skip the cleanup code.

---

## Q6: What is `functools.partial` and when would you use it?

`functools.partial` creates a new callable with some arguments of an existing function pre-filled:

```python
from functools import partial

def power(base, exponent):
    return base ** exponent

square = partial(power, exponent=2)
cube = partial(power, exponent=3)

square(5)   # 25
cube(4)     # 64
```

Real use cases:
- Adapting a function's signature to what an API expects: `map(partial(int, base=16), hex_strings)`
- Creating specialized versions of generic functions: `pretty_print = partial(json.dumps, indent=2, sort_keys=True)`
- Providing default arguments without writing a new function

---

## Q7: Why does `itertools.groupby` require sorted input?

`groupby` groups **consecutive** elements with the same key. If the data isn't sorted by key, identical keys that aren't adjacent will appear as separate groups:

```python
import itertools

data = [("A", 1), ("B", 2), ("A", 3)]   # A is not consecutive

for key, group in itertools.groupby(data, key=lambda x: x[0]):
    print(key, list(group))
# A [('A', 1)]
# B [('B', 2)]
# A [('A', 3)]   ← second "A" group!
```

The fix — sort before grouping:

```python
sorted_data = sorted(data, key=lambda x: x[0])
for key, group in itertools.groupby(sorted_data, key=lambda x: x[0]):
    print(key, list(group))
# A [('A', 1), ('A', 3)]
# B [('B', 2)]
```

`groupby` is designed for already-sorted data because it's O(n) — much cheaper than re-sorting a large dataset. If your data is already sorted (e.g., from a database query), you get grouping "for free."

---

## Q8: What is the Python GIL and how does it affect threading?

The **Global Interpreter Lock (GIL)** is a mutex in CPython that allows only one thread to execute Python bytecode at a time. It exists to protect CPython's memory management from concurrency bugs.

Consequences:
- **I/O-bound tasks** (network, file reads): threads ARE useful, because a thread releases the GIL while waiting for I/O
- **CPU-bound tasks** (computation, parsing): threads are NOT useful — only one thread runs at a time, so you don't get true parallelism

```
CPU-bound: use ProcessPoolExecutor (separate processes, no shared GIL)
I/O-bound: use ThreadPoolExecutor or asyncio
```

asyncio sidesteps the GIL issue entirely by running everything in a single thread cooperatively — it doesn't need the GIL because there's no true concurrency.

---

## Q9: What is the difference between `asyncio.gather` and running coroutines sequentially?

Sequential execution:
```python
result1 = await fetch(url1)   # wait for this to finish...
result2 = await fetch(url2)   # ...then start this
```
If each fetch takes 1 second, total time = 2 seconds.

`asyncio.gather`:
```python
result1, result2 = await asyncio.gather(fetch(url1), fetch(url2))
```
Both coroutines run **concurrently** — the event loop switches between them during their `await asyncio.sleep(...)` / I/O waits. Total time ≈ 1 second (time of the slowest).

`gather` is the primary tool for fan-out concurrency in asyncio. It returns results in the same order as the coroutines were passed, regardless of which finishes first. Use `as_completed()` if you want to process results as they arrive.

---

## Q10: What is `itertools.accumulate` and what does it produce?

`itertools.accumulate(iterable, func=operator.add)` produces a running aggregate. By default it sums, but you can pass any binary function:

```python
import itertools

list(itertools.accumulate([1, 2, 3, 4, 5]))
# [1, 3, 6, 10, 15]   ← running sum

list(itertools.accumulate([1, 2, 3, 4, 5], lambda a, b: a * b))
# [1, 2, 6, 24, 120]  ← running product

# Running maximum
list(itertools.accumulate([3, 1, 4, 1, 5, 9, 2, 6], max))
# [3, 3, 4, 4, 5, 9, 9, 9]
```

Useful for: running totals in financial data, cumulative metrics, finding the high-watermark in a series.

---

## Q11: What is the difference between `map(func, iterable)` and a list comprehension `[func(x) for x in iterable]`?

Functionally: `map` returns a **lazy iterator**; a list comprehension returns a **list** immediately.

```python
squares_map = map(lambda x: x**2, range(10))   # lazy iterator
squares_list = [x**2 for x in range(10)]        # list, computed now
```

When to prefer `map`:
- When you have a named function: `map(str, numbers)` vs `[str(n) for n in numbers]`
- When you want laziness (though a generator expression `(str(n) for n in numbers)` achieves the same)

When to prefer comprehension:
- When you need a list immediately
- When the transformation is complex (comprehensions are more readable with conditions)
- When you're filtering (`[x for x in data if condition]` vs `filter(condition, data)`)

In modern Python, comprehensions are generally preferred for readability. `map`/`filter` are most useful when the function already exists as a named callable.

---

## Q12: What are type hints and do they affect runtime behavior?

Type hints are annotations that specify the expected types of variables, parameters, and return values:

```python
def greet(name: str) -> str:
    return f"Hello, {name}"

def process(items: list[int], scale: float = 1.0) -> list[float]:
    return [x * scale for x in items]
```

**Type hints do NOT affect runtime behavior** — Python ignores them entirely at runtime. You can pass the wrong type and Python won't complain.

Their value is for:
1. **IDE autocompletion and error detection**: editors use them to offer suggestions and flag type mismatches
2. **Static type checkers**: `mypy` or `pyright` analyze your code without running it and report type errors
3. **Documentation**: they make function signatures self-documenting

```python
from typing import Optional

def find_user(user_id: int) -> Optional[str]:
    """Returns the username or None if not found."""
    ...
```

`Optional[str]` is equivalent to `str | None` (Python 3.10+ union syntax).
