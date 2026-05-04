# 03: Modules & Packages

## Overview

As programs grow, organizing code across multiple files becomes essential. Python's module system lets you split code into reusable modules, use the rich standard library, and install third-party packages. Understanding imports, virtual environments, and package management is essential for any real-world Python project.

## Key Concepts

- A **module** is any `.py` file; a **package** is a directory containing modules
- `import` makes other modules' code available in your file
- The standard library provides hundreds of modules — use them before reinventing
- `pip` installs third-party packages; always use a **virtual environment**
- `if __name__ == "__main__":` marks code that only runs when the file is executed directly

## Explanation

### Import Syntax

```python
# Import the whole module — access with module.name
import math
math.sqrt(16)        # 4.0
math.pi              # 3.141592...

# Import specific names — access directly
from math import sqrt, pi
sqrt(16)             # 4.0

# Import with alias — common for long names
import datetime as dt
import collections as col

# Import everything (avoid — pollutes namespace, hides origin)
from math import *
```

### Writing Your Own Modules

Any `.py` file is a module. Create `utils.py`:

```python
# utils.py
def add(a, b):
    return a + b

CONSTANT = 42
```

Then import it:

```python
# main.py (in the same directory)
import utils
utils.add(1, 2)      # 3
utils.CONSTANT       # 42

# Or
from utils import add
add(1, 2)
```

### `if __name__ == "__main__":`

When Python imports a module, it executes the file. To prevent test/demo code from running on import:

```python
# my_module.py

def useful_function():
    return 42

# This block only runs when you execute: python3 my_module.py
# It does NOT run when you do: import my_module
if __name__ == "__main__":
    print("Running as a script")
    print(useful_function())
```

This is a Python idiom you'll see everywhere. Always use it in modules that also serve as scripts.

### Packages

A package is a directory with an `__init__.py` file:

```
myproject/
├── main.py
└── mypackage/
    ├── __init__.py   # makes this a package (can be empty)
    ├── utils.py
    └── models.py
```

```python
from mypackage import utils
from mypackage.models import User
```

### Essential Standard Library Modules

| Module | Use |
|--------|-----|
| `os` | OS interaction, environment variables |
| `sys` | System info, argv, exit |
| `pathlib` | File path manipulation |
| `datetime` | Dates, times, and arithmetic |
| `json` | JSON encoding/decoding |
| `re` | Regular expressions |
| `math` | Math functions |
| `random` | Random numbers |
| `collections` | Counter, defaultdict, deque, namedtuple |
| `itertools` | Combinatoric tools |
| `functools` | Higher-order functions |
| `time` | Timing and delays |
| `logging` | Structured application logging |
| `argparse` | Command-line argument parsing |
| `unittest` | Testing framework |

### datetime

```python
from datetime import datetime, date, timedelta

now = datetime.now()
today = date.today()

print(now.strftime("%Y-%m-%d %H:%M:%S"))   # formatted string
birthday = date(1990, 6, 15)
age_days = (today - birthday).days

one_week = timedelta(days=7)
next_week = today + one_week
```

### collections

```python
from collections import Counter, defaultdict, namedtuple

# Counter — frequency counting
words = ["apple", "banana", "apple", "cherry", "banana", "apple"]
freq = Counter(words)
freq.most_common(2)   # [("apple", 3), ("banana", 2)]

# defaultdict — dict that auto-creates missing keys
groups = defaultdict(list)
for name, dept in [("Alice", "Eng"), ("Bob", "HR"), ("Carol", "Eng")]:
    groups[dept].append(name)
# {"Eng": ["Alice", "Carol"], "HR": ["Bob"]}

# namedtuple — lightweight struct
Point = namedtuple("Point", ["x", "y"])
p = Point(3, 4)
p.x   # 3
p.y   # 4
```

### Virtual Environments

A virtual environment isolates your project's dependencies from system Python:

```bash
# Create a virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate     # macOS/Linux
venv\Scripts\activate        # Windows

# Install packages
pip install requests pandas

# Save dependencies
pip freeze > requirements.txt

# Install from requirements
pip install -r requirements.txt

# Deactivate when done
deactivate
```

**Rule:** Always use a virtual environment for any project. Never install packages globally.

### pip

```bash
pip install package_name           # install latest
pip install package_name==2.1.0    # specific version
pip install "package_name>=2.0"    # minimum version
pip uninstall package_name
pip list                           # show installed packages
pip show package_name              # details about a package
```

## Example

```python
# modules_example.py — using the standard library effectively

import os
import sys
import random
from datetime import datetime, timedelta
from collections import Counter, defaultdict
from pathlib import Path

# --- os and sys ---
print("Python executable:", sys.executable)
print("Current directory:", os.getcwd())
print("HOME environment variable:", os.environ.get("HOME", "not set"))

# sys.argv contains command-line arguments
script_name = sys.argv[0]
print(f"Script: {script_name}")

# --- datetime ---
now = datetime.now()
print(f"\nCurrent time: {now.strftime('%Y-%m-%d %H:%M:%S')}")

deadline = now + timedelta(days=30)
print(f"30 days from now: {deadline.strftime('%Y-%m-%d')}")

# --- random ---
random.seed(42)   # reproducible results
numbers = random.sample(range(1, 50), 6)   # lottery numbers
print(f"\nLottery numbers: {sorted(numbers)}")

words = ["apple", "banana", "cherry"]
print(f"Random word: {random.choice(words)}")

# --- collections.Counter ---
text = "the quick brown fox jumps over the lazy dog"
char_freq = Counter(text.replace(" ", ""))
print(f"\nTop 5 characters: {char_freq.most_common(5)}")

# --- collections.defaultdict ---
# Group files by extension
files = ["main.py", "utils.py", "README.md", "data.json", "config.json", "test.py"]
by_ext = defaultdict(list)
for f in files:
    ext = Path(f).suffix
    by_ext[ext].append(f)

print("\nFiles by extension:")
for ext, names in sorted(by_ext.items()):
    print(f"  {ext}: {', '.join(names)}")
```

## Exercise

**Build a command-line word frequency analyzer.**

Create `word_freq.py` that:
1. Uses `sys.argv` to accept a filename as a command-line argument (e.g., `python3 word_freq.py myfile.txt`)
2. If no filename provided, print usage instructions and exit with `sys.exit(1)`
3. If the file doesn't exist, print an error and exit
4. Read the file and use `collections.Counter` to count word frequencies (ignore case, strip punctuation)
5. Print the top 10 most common words with their counts, formatted nicely
6. Print total word count and unique word count
7. Save the results to `word_freq_results.txt`

Test it by creating a sample text file with repeated words, or use any text file you have.

**Hint:** Strip punctuation from words using `word.strip(".,!?;:\"'()")` before counting.

## What's Next

With modules and packages understood, the next topic covers object-oriented programming — using classes to model real-world concepts and organize complex programs.
