# 02: Variables & Data Types

## Overview

Variables store data so you can use it later. Python is dynamically typed — you don't declare types explicitly, and a variable can hold any kind of value. Understanding Python's core data types is essential because they each behave differently and are suited for different tasks.

## Key Concepts

- Variables are created with `=` — no `var`, `let`, or type declaration needed
- Python has 5 core scalar types: `int`, `float`, `str`, `bool`, `NoneType`
- `type()` tells you what type a value is
- Type conversion functions: `int()`, `float()`, `str()`, `bool()`
- Variables are references to objects, not boxes containing values

## Explanation

### Creating Variables

```python
name = "Alice"
age = 30
height = 5.7
is_student = True
nothing = None
```

Variable names must start with a letter or underscore, contain only letters/digits/underscores, and are case-sensitive (`name` and `Name` are different variables).

### Integers (`int`)

Whole numbers, positive or negative, of arbitrary size:
```python
x = 42
y = -100
big = 10_000_000   # underscores for readability (Python 3.6+)
```

### Floats (`float`)

Numbers with decimal points, stored as IEEE 754 doubles:
```python
pi = 3.14159
tiny = 1.5e-10   # scientific notation
```

**Gotcha:** Floating point arithmetic is not perfectly precise.
```python
>>> 0.1 + 0.2
0.30000000000000004
```
For financial math, use the `decimal` module instead.

### Strings (`str`)

Text data, enclosed in single or double quotes — they're interchangeable:
```python
greeting = "Hello"
name = 'World'
multiline = """This spans
multiple lines"""
```

Strings are immutable — you can't change individual characters. More string operations are covered in Phase 2.

### Booleans (`bool`)

Only two values: `True` and `False` (capital first letter):
```python
logged_in = True
is_empty = False
```

Booleans are a subclass of `int` — `True == 1` and `False == 0`.

### None

`None` represents the absence of a value (like `null` in other languages):
```python
result = None   # not yet computed
```

### Checking Types

```python
type(42)        # <class 'int'>
type(3.14)      # <class 'float'>
type("hi")      # <class 'str'>
type(True)      # <class 'bool'>
type(None)      # <class 'NoneType'>
```

### Type Conversion

```python
int("42")       # 42
int(3.9)        # 3 (truncates, does NOT round)
float("3.14")   # 3.14
str(100)        # "100"
bool(0)         # False
bool("")        # False
bool("hello")   # True
bool(42)        # True
```

**Gotcha:** `int("3.14")` raises a ValueError — you must convert to float first: `int(float("3.14"))`.

### Arithmetic Operators

```python
5 + 3    # 8     addition
5 - 3    # 2     subtraction
5 * 3    # 15    multiplication
5 / 3    # 1.666... always returns float
5 // 3   # 1     floor division (integer result)
5 % 3    # 2     modulo (remainder)
5 ** 3   # 125   exponentiation
```

### Multiple Assignment

```python
x = y = z = 0        # all three set to 0
a, b, c = 1, 2, 3    # unpacking — a=1, b=2, c=3
a, b = b, a          # swap without a temp variable
```

## Example

```python
# data_types.py — exploring Python's core types

# Basic variables
name = "Alice"
age = 28
gpa = 3.85
is_enrolled = True
major = None   # undeclared yet

# Print with type information
print(name, type(name))          # Alice <class 'str'>
print(age, type(age))            # 28 <class 'int'>
print(gpa, type(gpa))            # 3.85 <class 'float'>
print(is_enrolled, type(is_enrolled))  # True <class 'bool'>
print(major, type(major))        # None <class 'NoneType'>

# Arithmetic
years_left = 4 - (age - 18)     # negative if already graduated
credits = 15 * 4                 # credits per semester * semesters
gpa_points = int(gpa * 100)     # 385 — truncated

print("Credits completed:", credits)
print("GPA as integer points:", gpa_points)

# Type conversion
age_as_string = str(age)
print("Age as string:", age_as_string, type(age_as_string))

# Truthiness
print(bool(0))      # False
print(bool(""))     # False
print(bool(name))   # True — non-empty string is truthy

# Swap two variables
x, y = 10, 20
x, y = y, x
print(x, y)  # 20 10
```

## Exercise

**Build a simple unit converter.**

Create `converter.py` that converts a temperature from Celsius to Fahrenheit and Kelvin.

Requirements:
1. Store a Celsius value in a variable (e.g., `celsius = 100`)
2. Calculate Fahrenheit: `F = (C * 9/5) + 32`
3. Calculate Kelvin: `K = C + 273.15`
4. Print all three values with descriptive labels
5. Also print the type of each result — which are floats vs ints?

**Stretch:** Add a second variable for another temperature (e.g., body temperature 37°C) and convert that one too.

**Hint:** `9/5` in Python 3 returns `1.8` (float division), which is what you want.

## What's Next

With variables and types in hand, the next topic covers control flow — making decisions and repeating actions with conditionals and loops.
