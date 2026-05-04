# 03: Control Flow

## Overview

Control flow determines the order in which your code runs. Without it, every program would execute the same steps every time. Conditionals let you choose between paths based on data; loops let you repeat actions. These two constructs are the foundation of all program logic.

## Key Concepts

- `if / elif / else` for branching based on conditions
- `for` loops iterate over a sequence
- `while` loops repeat until a condition becomes false
- `break` exits a loop early; `continue` skips to the next iteration
- `range()` generates sequences of numbers for for-loops
- Comparison operators: `==`, `!=`, `<`, `>`, `<=`, `>=`
- Logical operators: `and`, `or`, `not`

## Explanation

### Conditionals

```python
if condition:
    # runs if condition is True
elif other_condition:
    # runs if first was False and this is True
else:
    # runs if all above were False
```

The condition is any expression that evaluates to `True` or `False`. Remember: empty strings, `0`, `None`, empty lists all evaluate to `False` (they are "falsy").

```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
elif score >= 70:
    grade = "C"
else:
    grade = "F"
```

### Comparison Operators

```python
x == y    # equal (note: two equals signs, not one)
x != y    # not equal
x < y     # less than
x > y     # greater than
x <= y    # less than or equal
x >= y    # greater than or equal
x is y    # identity (same object in memory)
x is None # always use `is` when checking for None, not ==
```

**Gotcha:** `==` checks value equality. `is` checks identity (same object). For `None`, always use `is None`, never `== None`.

### Logical Operators

```python
True and False   # False — both must be True
True or False    # True — at least one must be True
not True         # False
```

Short-circuit evaluation: `and` stops at the first `False`, `or` stops at the first `True`.

### for Loops

`for` iterates over any iterable (list, string, range, etc.):

```python
for item in collection:
    # do something with item
```

`range(n)` generates integers from 0 to n-1:
```python
for i in range(5):        # 0, 1, 2, 3, 4
    print(i)

for i in range(2, 10, 2): # 2, 4, 6, 8 (start, stop, step)
    print(i)
```

### while Loops

Runs as long as the condition is True:

```python
count = 0
while count < 5:
    print(count)
    count += 1   # don't forget to update the condition variable!
```

**Gotcha:** Forgetting to update the loop variable causes an infinite loop. Press `Ctrl+C` to stop a runaway program.

### break and continue

```python
for i in range(10):
    if i == 5:
        break       # exit the loop entirely
    if i % 2 == 0:
        continue    # skip even numbers, go to next iteration
    print(i)        # prints 1, 3
```

### pass

A no-op placeholder — does nothing. Useful when syntax requires a block but you have nothing to put there yet:

```python
if condition:
    pass   # TODO: implement this later
```

### Ternary (Inline if)

A compact way to choose between two values:

```python
label = "adult" if age >= 18 else "minor"
```

## Example

```python
# control_flow.py — conditionals and loops in action

# --- Conditionals ---
def classify_bmi(bmi):
    if bmi < 18.5:
        return "Underweight"
    elif bmi < 25.0:
        return "Normal"
    elif bmi < 30.0:
        return "Overweight"
    else:
        return "Obese"

print(classify_bmi(22.4))   # Normal
print(classify_bmi(31.0))   # Obese

# --- for loop with range ---
print("\nSquares from 1 to 5:")
for n in range(1, 6):
    print(f"  {n}^2 = {n**2}")

# --- for loop over a string ---
word = "Python"
vowels = 0
for char in word:
    if char.lower() in "aeiou":
        vowels += 1
print(f"\n'{word}' has {vowels} vowels")

# --- while loop ---
print("\nCollatz sequence starting at 27:")
n = 27
steps = 0
while n != 1:
    if n % 2 == 0:
        n = n // 2
    else:
        n = 3 * n + 1
    steps += 1
print(f"  Reached 1 in {steps} steps")

# --- break and continue ---
print("\nFirst 5 numbers not divisible by 3:")
count = 0
n = 0
while True:
    n += 1
    if n % 3 == 0:
        continue    # skip multiples of 3
    print(f"  {n}")
    count += 1
    if count == 5:
        break       # stop after finding 5
```

## Exercise

**Build a number guessing game.**

Create `guessing_game.py` that:
1. Sets a secret number (hardcode it, e.g., `secret = 42`)
2. Uses a `while` loop to keep asking the user to guess
3. Uses `input()` to read a guess (note: `input()` returns a string — convert it with `int()`)
4. Prints "Too low", "Too high", or "Correct!" based on the guess
5. Counts how many guesses it took and prints that when they win
6. Stops the loop when they guess correctly

Requirements:
- Must use a `while` loop with `break`
- Must use `if/elif/else`
- Must convert user input to int with error in mind (wrap in `try/except ValueError` if you've read ahead, otherwise just use `int()`)

**Hint:** `guess = int(input("Your guess: "))` reads a number from the user.

## What's Next

Control flow gives you branching and looping — now learn how to wrap logic into reusable units with functions.
