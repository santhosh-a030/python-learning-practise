# 05: Error Handling

## Overview

Errors are inevitable — bad user input, missing files, network failures, unexpected data. Python's exception system lets you anticipate and handle these situations gracefully instead of crashing. Good error handling makes programs robust, user-friendly, and easier to debug.

## Key Concepts

- `try / except` catches exceptions so your program can respond instead of crash
- `else` runs if no exception occurred; `finally` always runs (cleanup code)
- `raise` lets you throw an exception deliberately
- Create custom exception classes by inheriting from `Exception`
- Be specific about which exceptions you catch — never use bare `except:`

## Explanation

### The Exception Hierarchy

Python exceptions form a hierarchy. Common ones:

```
BaseException
├── SystemExit          — sys.exit() was called
├── KeyboardInterrupt   — Ctrl+C
└── Exception           — base for all "normal" errors
    ├── ValueError      — wrong type of value (e.g., int("abc"))
    ├── TypeError       — wrong type altogether (e.g., "a" + 1)
    ├── KeyError        — dict key not found
    ├── IndexError      — list index out of range
    ├── AttributeError  — object has no such attribute
    ├── NameError       — variable not defined
    ├── FileNotFoundError — file doesn't exist
    ├── PermissionError — no access to file/resource
    ├── ZeroDivisionError — division by zero
    ├── RuntimeError    — generic error at runtime
    └── StopIteration   — end of iterator (usually internal)
```

### Basic try/except

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Can't divide by zero!")

# Catch multiple exception types
try:
    value = int(input("Enter a number: "))
except ValueError:
    print("That's not a valid number")
except KeyboardInterrupt:
    print("\nCancelled")

# Catch multiple in one line
try:
    ...
except (ValueError, TypeError) as e:
    print(f"Input error: {e}")
```

### else and finally

```python
try:
    result = int("42")
except ValueError:
    print("Bad input")
else:
    # Runs only if NO exception was raised
    print(f"Success: {result}")
finally:
    # ALWAYS runs — use for cleanup
    print("Done (success or failure)")
```

`finally` is crucial for cleanup — closing files, releasing locks, closing database connections. (The `with` statement handles this automatically for files.)

### The Exception Object

Use `as` to capture the exception and inspect it:

```python
try:
    open("nonexistent.txt")
except FileNotFoundError as e:
    print(f"Error: {e}")           # [Errno 2] No such file or directory: 'nonexistent.txt'
    print(f"Type: {type(e).__name__}")  # FileNotFoundError
```

### Raising Exceptions

```python
def set_age(age):
    if not isinstance(age, int):
        raise TypeError(f"Age must be an int, got {type(age).__name__}")
    if age < 0 or age > 150:
        raise ValueError(f"Age {age} is out of valid range (0–150)")
    return age

# Re-raise inside an except block
try:
    something_risky()
except Exception as e:
    log_error(e)
    raise   # re-raises the same exception
```

### Custom Exceptions

Define domain-specific exceptions by inheriting from `Exception`:

```python
class AppError(Exception):
    """Base class for all application errors."""

class InsufficientFundsError(AppError):
    def __init__(self, amount, balance):
        self.amount = amount
        self.balance = balance
        super().__init__(
            f"Cannot withdraw ${amount:.2f}: balance is only ${balance:.2f}"
        )

class AccountLockedError(AppError):
    pass

# Usage
try:
    raise InsufficientFundsError(500, 123.45)
except InsufficientFundsError as e:
    print(e)          # Cannot withdraw $500.00: balance is only $123.45
    print(e.amount)   # 500
    print(e.balance)  # 123.45
except AppError as e:
    print(f"App error: {e}")
```

Custom exceptions make code more self-documenting and let callers catch specific error types.

### What NOT to Do

```python
# BAD — catches everything, hides bugs
try:
    do_something()
except:
    pass

# BAD — too broad
try:
    do_something()
except Exception:
    pass

# GOOD — specific, with logging or recovery
try:
    do_something()
except SpecificError as e:
    handle_it(e)
```

### EAFP vs LBYL

Python favors EAFP ("Easier to Ask Forgiveness than Permission"):

```python
# LBYL (Look Before You Leap) — check first
if "key" in data:
    value = data["key"]

# EAFP (Pythonic) — try and handle failure
try:
    value = data["key"]
except KeyError:
    value = default
```

Both styles are valid. Use `dict.get()` when you just want a default:
```python
value = data.get("key", default)
```

## Example

```python
# error_handling.py — robust file parser with custom exceptions

import json
from pathlib import Path


class ParseError(Exception):
    """Raised when file content cannot be parsed."""
    def __init__(self, path, reason):
        self.path = path
        self.reason = reason
        super().__init__(f"Failed to parse '{path}': {reason}")


class ValidationError(Exception):
    """Raised when parsed data fails validation."""
    def __init__(self, field, value, message):
        self.field = field
        self.value = value
        super().__init__(f"Validation failed for field '{field}': {message}")


def load_config(path):
    """Load and validate a JSON config file."""
    path = Path(path)

    # File existence check
    if not path.exists():
        raise FileNotFoundError(f"Config file not found: {path}")

    # Parse JSON
    try:
        with open(path, "r", encoding="utf-8") as f:
            data = json.load(f)
    except json.JSONDecodeError as e:
        raise ParseError(path, f"Invalid JSON at line {e.lineno}") from e
    except PermissionError:
        raise PermissionError(f"No read access to {path}")

    # Validate required fields
    required = ["host", "port", "database"]
    for field in required:
        if field not in data:
            raise ValidationError(field, None, "required field is missing")

    port = data["port"]
    if not isinstance(port, int) or not (1 <= port <= 65535):
        raise ValidationError("port", port, "must be an integer between 1 and 65535")

    return data


def safe_load_config(path):
    """Load config, returning None on failure (with logging)."""
    try:
        config = load_config(path)
        print(f"Config loaded successfully from {path}")
        return config
    except FileNotFoundError as e:
        print(f"[ERROR] {e}")
    except ParseError as e:
        print(f"[ERROR] {e}")
    except ValidationError as e:
        print(f"[ERROR] {e}")
    except Exception as e:
        print(f"[UNEXPECTED ERROR] {type(e).__name__}: {e}")
        raise   # re-raise unexpected errors
    return None


# --- Demo ---
# Write a valid config
Path("config.json").write_text(
    json.dumps({"host": "localhost", "port": 5432, "database": "mydb"}),
    encoding="utf-8"
)

# Write an invalid config
Path("bad_config.json").write_text('{"host": "localhost"}', encoding="utf-8")  # missing fields
Path("broken.json").write_text("not valid json at all", encoding="utf-8")

configs_to_try = ["config.json", "bad_config.json", "broken.json", "missing.json"]

for config_path in configs_to_try:
    print(f"\nLoading {config_path}...")
    result = safe_load_config(config_path)
    if result:
        print(f"  Connected to {result['host']}:{result['port']}/{result['database']}")
```

## Exercise

**Build a robust user input parser.**

Create `input_parser.py` with:

1. Custom exceptions:
   - `InputError(Exception)` — base
   - `EmptyInputError(InputError)` — input was blank
   - `OutOfRangeError(InputError)` — number out of bounds; store `value`, `min_val`, `max_val`

2. Functions:
   - `parse_int(text, min_val=None, max_val=None)` — converts text to int, raises appropriate custom exceptions
   - `parse_date(text)` — parses a "YYYY-MM-DD" string using `datetime.strptime`; raises `InputError` with a friendly message on bad format
   - `parse_positive_float(text)` — parses a float and raises if <= 0

3. A main block that demonstrates each function with both valid and invalid inputs, using try/except to print friendly error messages

**Hint:** `datetime.strptime("2024-01-15", "%Y-%m-%d")` parses a date string. It raises `ValueError` on bad format — catch that and re-raise as your custom `InputError`.

## What's Next

You've completed Phase 2 — you can now handle files, organize code into modules and classes, and deal with errors gracefully. Phase 3 starts with comprehensions and generators, which unlock concise, memory-efficient Python idioms.
