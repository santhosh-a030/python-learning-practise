# 01: Introduction & Setup

## Overview

Python is an interpreted, dynamically typed language created by Guido van Rossum in 1991. Its guiding philosophy — "there should be one obvious way to do it" — means Python code tends to be clean, readable, and consistent. Before writing programs, you need Python installed and an understanding of how to run code.

## Key Concepts

- Python is interpreted: code runs line by line, no compilation step
- The REPL (Read-Eval-Print Loop) lets you experiment interactively
- Python files use the `.py` extension
- Python 3 is the current version (Python 2 is dead — don't use it)
- Indentation is syntax: Python uses whitespace to define code blocks

## Explanation

### Installing Python

On macOS, Python 3 can be installed via Homebrew (`brew install python`) or downloaded from python.org. Check your version:

```bash
python3 --version
```

On most Linux systems, Python 3 is pre-installed. On Windows, download from python.org or use the Microsoft Store.

### The REPL

Type `python3` in your terminal to enter an interactive session. Every expression you type is immediately evaluated and printed:

```
>>> 2 + 2
4
>>> "hello".upper()
'HELLO'
>>> quit()
```

This is your best tool for quick experiments. Use it constantly.

### Running a Script

Create a file called `hello.py` and run it:

```bash
python3 hello.py
```

### The `print()` Function

`print()` outputs values to the terminal. It's the most basic way to see what your program is doing.

### Indentation is Mandatory

Python uses 4-space indentation to define code blocks. This is not stylistic — it's the syntax. Mixing spaces and tabs will cause errors. A standard editor will handle this for you.

```python
if True:
    print("indented block")  # 4 spaces — this is inside the if
print("not indented")         # this is outside the if
```

### The `import this` Easter Egg

Run `import this` in the REPL to see "The Zen of Python" — 19 aphorisms that describe Python's design philosophy. Worth reading once.

## Example

```python
# hello.py — your first Python script

# print() sends output to the terminal
print("Hello, world!")

# You can print multiple values — they get joined with a space
print("Python", "is", "great")

# Expressions are evaluated before printing
print(2 + 2)
print(10 / 3)

# Check what Python version is running at runtime
import sys
print("Python version:", sys.version)
```

Run it:
```bash
python3 hello.py
```

Expected output:
```
Hello, world!
Python is great
4
3.3333333333333335
Python version: 3.12.0 (...)
```

## Exercise

**Build a personal introduction script.**

Create a file called `intro.py` that:
1. Prints your name
2. Prints your reason for learning Python
3. Prints the result of a calculation (e.g., how many days until some future event)
4. Prints the Python version using `sys.version`

Requirements:
- Must use `print()` at least 4 times
- Must import the `sys` module and use `sys.version`
- Must include at least one arithmetic expression

**Hint:** `import sys` must come before you use `sys.version`. Imports go at the top of the file.

## What's Next

With Python running and your first script working, the next topic covers the building blocks of all programs: variables and data types.
