# 02: Decorators & Context Managers

## Overview

Decorators are a way to wrap a function with additional behavior without modifying the function itself. Context managers are objects that manage setup and teardown around a block of code. Both are advanced Python features that appear constantly in real libraries and frameworks — understanding them lets you read professional Python code and write reusable infrastructure of your own.

## Key Concepts

- A decorator is a function that takes a function and returns a modified function
- `@decorator` syntax is syntactic sugar for `func = decorator(func)`
- `functools.wraps` preserves the original function's metadata
- Context managers implement `__enter__` and `__exit__` (or use `@contextmanager`)
- `with` statements call `__enter__` at the start and `__exit__` at the end (even on error)

## Explanation

### Functions Are First-Class Objects

Before decorators, you need to understand that functions can be passed around like any value:

```python
def greet(name):
    return f"Hello, {name}"

# Functions can be assigned to variables
say_hello = greet
say_hello("Alice")   # "Hello, Alice"

# Functions can be passed as arguments
def apply(func, value):
    return func(value)

apply(greet, "Bob")   # "Hello, Bob"

# Functions can be returned from functions
def make_multiplier(n):
    def multiplier(x):
        return x * n     # 'n' is captured from outer scope (closure)
    return multiplier

double = make_multiplier(2)
double(5)   # 10
```

### Writing a Decorator

A decorator is a function that wraps another function:

```python
import functools

def my_decorator(func):
    @functools.wraps(func)   # preserves func's name, docstring, etc.
    def wrapper(*args, **kwargs):
        print(f"Before {func.__name__}")
        result = func(*args, **kwargs)   # call the original function
        print(f"After {func.__name__}")
        return result
    return wrapper

@my_decorator
def say_hello(name):
    """Greet someone."""
    print(f"Hello, {name}!")

say_hello("Alice")
# Before say_hello
# Hello, Alice!
# After say_hello
```

`@my_decorator` on `say_hello` is exactly equivalent to `say_hello = my_decorator(say_hello)`.

### Practical Decorators

```python
import time
import functools

# Timing decorator
def timer(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

# Retry decorator with arguments
def retry(max_attempts=3, delay=1.0):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_attempts:
                        raise
                    print(f"Attempt {attempt} failed: {e}. Retrying...")
                    time.sleep(delay)
        return wrapper
    return decorator

@retry(max_attempts=3, delay=0.5)
def fetch_data(url):
    # might fail transiently
    ...
```

### Stacking Decorators

Multiple decorators apply bottom-up:

```python
@timer
@retry(max_attempts=3)
def my_func():
    ...
# Equivalent to: timer(retry(max_attempts=3)(my_func))
```

### @property (Review)

`@property` is a built-in decorator that turns a method into an attribute:

```python
class Circle:
    def __init__(self, radius):
        self._radius = radius

    @property
    def radius(self):
        return self._radius

    @radius.setter
    def radius(self, value):
        if value <= 0:
            raise ValueError("Radius must be positive")
        self._radius = value

    @property
    def area(self):
        return 3.14159 * self._radius ** 2
```

### Context Managers

A context manager controls what happens when you enter and exit a `with` block:

```python
class ManagedResource:
    def __enter__(self):
        print("Acquiring resource")
        return self   # value bound to 'as' variable

    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Releasing resource")
        # Return True to suppress exceptions; False to let them propagate
        return False

with ManagedResource() as r:
    print("Using resource")
# Output:
# Acquiring resource
# Using resource
# Releasing resource
```

If an exception occurs inside the `with` block, `__exit__` is called with the exception info. Returning `False` (or `None`) from `__exit__` lets the exception propagate.

### @contextmanager

The `contextlib.contextmanager` decorator lets you write context managers as generator functions — much simpler:

```python
from contextlib import contextmanager
import time

@contextmanager
def timer_block(label):
    start = time.perf_counter()
    try:
        yield   # the 'with' block runs here
    finally:
        elapsed = time.perf_counter() - start
        print(f"{label}: {elapsed:.4f}s")

with timer_block("data processing"):
    data = [x**2 for x in range(1_000_000)]

@contextmanager
def temporary_file(suffix=".tmp"):
    from pathlib import Path
    import tempfile
    path = Path(tempfile.mktemp(suffix=suffix))
    try:
        yield path
    finally:
        if path.exists():
            path.unlink()

with temporary_file(".json") as tmp:
    tmp.write_text('{"key": "value"}')
    data = tmp.read_text()
    print(data)
# file is deleted after the with block
```

## Example

```python
# decorators_context_managers.py — production-quality patterns

import time
import functools
import logging
from contextlib import contextmanager

logging.basicConfig(level=logging.INFO, format="%(levelname)s: %(message)s")
logger = logging.getLogger(__name__)


# --- Decorator: log function calls ---
def log_calls(func):
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        arg_str = ", ".join(
            [repr(a) for a in args] +
            [f"{k}={v!r}" for k, v in kwargs.items()]
        )
        logger.info(f"Calling {func.__name__}({arg_str})")
        try:
            result = func(*args, **kwargs)
            logger.info(f"{func.__name__} returned {result!r}")
            return result
        except Exception as e:
            logger.error(f"{func.__name__} raised {type(e).__name__}: {e}")
            raise
    return wrapper


# --- Decorator factory: validate argument types ---
def validate_types(**type_map):
    """Decorator that validates argument types at runtime."""
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            # Get parameter names
            import inspect
            sig = inspect.signature(func)
            bound = sig.bind(*args, **kwargs)
            for param, expected_type in type_map.items():
                if param in bound.arguments:
                    value = bound.arguments[param]
                    if not isinstance(value, expected_type):
                        raise TypeError(
                            f"{func.__name__}: '{param}' must be "
                            f"{expected_type.__name__}, got {type(value).__name__}"
                        )
            return func(*args, **kwargs)
        return wrapper
    return decorator


@log_calls
@validate_types(x=int, y=int)
def divide(x, y):
    """Divide x by y."""
    if y == 0:
        raise ZeroDivisionError("Cannot divide by zero")
    return x / y


# --- Context manager: database-like transaction ---
class FakeDatabase:
    def __init__(self):
        self._data = {}
        self._pending = {}

    @contextmanager
    def transaction(self):
        self._pending = dict(self._data)   # copy current state
        try:
            yield self._pending
            self._data = self._pending     # commit on success
            logger.info("Transaction committed")
        except Exception:
            logger.info("Transaction rolled back")
            raise                          # propagate the exception

    def get(self, key):
        return self._data.get(key)


# --- Demo ---
print("=== Decorator demo ===")
print(divide(10, 2))

try:
    divide("10", 2)
except TypeError as e:
    print(f"Caught: {e}")

try:
    divide(10, 0)
except ZeroDivisionError as e:
    print(f"Caught: {e}")

print("\n=== Context manager demo ===")
db = FakeDatabase()

# Successful transaction
with db.transaction() as tx:
    tx["user:1"] = {"name": "Alice", "email": "alice@example.com"}
    tx["user:2"] = {"name": "Bob", "email": "bob@example.com"}

print("After commit:", db.get("user:1"))

# Failed transaction (should rollback)
try:
    with db.transaction() as tx:
        tx["user:1"] = {"name": "CORRUPTED"}
        raise RuntimeError("Something went wrong mid-transaction")
except RuntimeError:
    pass

print("After rollback:", db.get("user:1"))  # still original data
```

## Exercise

**Build a caching decorator and a timing context manager.**

Create `tools.py` with:

1. `cache` decorator — memoizes function results (cache the return value for each unique set of arguments)
   - Use a dict to store `{args: result}` as a closure inside the decorator
   - Print a message when a cache hit occurs vs a fresh computation
   - Works on any function with hashable arguments

2. `@contextmanager` named `timed(label)` — measures and prints elapsed time for a code block

3. `suppress(*exception_types)` — a context manager that silently swallows the specified exception types (similar to `contextlib.suppress`). If the exception type is not listed, it should propagate.

Test all three:
- `cache`: apply to a slow Fibonacci function (one that recursively calls itself without caching — compare speed with and without)
- `timed`: wrap a computationally heavy operation
- `suppress`: wrap code that sometimes raises `ValueError` or `KeyError`

**Hint for cache:** `args` in `wrapper(*args, **kwargs)` is already a tuple — it's hashable as long as all elements are. For simplicity, ignore `**kwargs` in the cache key.

## What's Next

The next topic covers functional programming techniques — lambda, map, filter, and the powerful `itertools` and `functools` modules.
