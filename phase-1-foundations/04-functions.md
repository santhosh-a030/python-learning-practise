# 04: Functions

## Overview

Functions let you name and reuse a block of code. Instead of writing the same logic repeatedly, you define it once and call it whenever needed. Good functions are focused, testable, and make programs much easier to understand and maintain. Functions are first-class objects in Python — you can assign them to variables, pass them around, and return them from other functions.

## Key Concepts

- Define with `def`, call by name with parentheses
- Parameters are the inputs; `return` sends back a value
- Default parameter values make arguments optional
- `*args` collects extra positional arguments; `**kwargs` collects keyword arguments
- Scope: variables inside a function are local unless declared `global`
- Functions without a `return` statement implicitly return `None`

## Explanation

### Basic Definition

```python
def function_name(parameter1, parameter2):
    # body
    return result
```

### Parameters and Arguments

- **Parameters** are the names in the function definition
- **Arguments** are the values you pass when calling the function

```python
def greet(name):          # 'name' is a parameter
    return f"Hello, {name}!"

greet("Alice")            # "Alice" is an argument
```

### Default Parameter Values

Make arguments optional by giving them a default:

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

greet("Alice")              # "Hello, Alice!"
greet("Alice", "Hi")        # "Hi, Alice!"
greet("Alice", greeting="Hey")  # "Hey, Alice!" — keyword argument
```

**Gotcha:** Never use a mutable default (like a list or dict). This is a classic Python trap:

```python
# WRONG — the list is shared across all calls
def add_item(item, items=[]):
    items.append(item)
    return items

# RIGHT — use None and create a new list inside
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

### Return Values

A function can return any value. Without `return`, it returns `None`.

```python
def divide(a, b):
    if b == 0:
        return None   # explicit early return
    return a / b

result = divide(10, 2)   # 5.0
result = divide(10, 0)   # None
```

You can return multiple values as a tuple:
```python
def min_max(numbers):
    return min(numbers), max(numbers)   # returns a tuple

lo, hi = min_max([3, 1, 4, 1, 5])     # unpacking
```

### Variable Scope

Variables defined inside a function are **local** — they don't exist outside:

```python
def my_func():
    x = 10   # local variable

my_func()
print(x)   # NameError: x is not defined
```

Functions can read variables from the enclosing scope, but to modify a global variable, you must declare it:

```python
count = 0

def increment():
    global count    # without this, Python creates a local 'count'
    count += 1
```

In practice, using `global` is a code smell. Prefer returning values instead.

### *args and **kwargs

Collect an arbitrary number of arguments:

```python
def add_all(*args):       # args is a tuple
    return sum(args)

add_all(1, 2, 3, 4)       # 10

def describe(**kwargs):   # kwargs is a dict
    for key, value in kwargs.items():
        print(f"{key}: {value}")

describe(name="Alice", age=30)
```

### Docstrings

Document your function with a string as the first line of the body:

```python
def calculate_area(radius):
    """Calculate the area of a circle given its radius."""
    return 3.14159 * radius ** 2
```

Access it with `help(calculate_area)` or `calculate_area.__doc__`.

## Example

```python
# functions.py — building useful, reusable functions

def celsius_to_fahrenheit(celsius):
    """Convert Celsius to Fahrenheit."""
    return (celsius * 9 / 5) + 32


def is_prime(n):
    """Return True if n is a prime number."""
    if n < 2:
        return False
    for i in range(2, int(n**0.5) + 1):
        if n % i == 0:
            return False
    return True


def fizzbuzz(n):
    """Return FizzBuzz result for a single number."""
    if n % 15 == 0:
        return "FizzBuzz"
    elif n % 3 == 0:
        return "Fizz"
    elif n % 5 == 0:
        return "Buzz"
    else:
        return str(n)


def stats(numbers):
    """Return (min, max, average) for a list of numbers."""
    if not numbers:
        return None, None, None
    total = sum(numbers)
    return min(numbers), max(numbers), total / len(numbers)


# --- Using the functions ---
print(celsius_to_fahrenheit(100))   # 212.0
print(celsius_to_fahrenheit(0))     # 32.0

primes = [n for n in range(2, 30) if is_prime(n)]
print("Primes under 30:", primes)

print("\nFizzBuzz 1-20:")
for i in range(1, 21):
    print(fizzbuzz(i), end=" ")
print()

data = [4, 8, 15, 16, 23, 42]
lo, hi, avg = stats(data)
print(f"\nStats: min={lo}, max={hi}, avg={avg:.2f}")
```

## Exercise

**Build a simple calculator with a menu.**

Create `calculator.py` with:
1. Four functions: `add(a, b)`, `subtract(a, b)`, `multiply(a, b)`, `divide(a, b)`
   - `divide` should return `None` (or print an error) if `b == 0`
2. A `calculate(operation, a, b)` function that calls the right one based on `operation` string (`"add"`, `"subtract"`, `"multiply"`, `"divide"`)
3. A main block that calls `calculate` with at least 5 different combinations and prints results

Requirements:
- All four operation functions must have docstrings
- `calculate()` must use `if/elif/else` to dispatch to the right function
- Must handle division by zero gracefully

**Stretch:** Make `add` and `multiply` accept `*args` so they can handle more than two numbers.

## What's Next

With functions mastered, the next topic introduces Python's built-in collection types — lists, tuples, dicts, and sets — which are how you work with groups of data.
