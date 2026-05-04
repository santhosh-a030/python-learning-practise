# Quiz: Python — Phase 2 (Core Skills)

---

## Q1: Why should you always use `with open(...)` instead of `f = open(...); f.close()`?

The `with` statement guarantees the file is closed **even if an exception occurs inside the block**. Without it:

```python
f = open("data.txt", "r")
content = f.read()        # if this raises an exception...
f.close()                 # ...this line never runs — file stays open
```

With `with`:
```python
with open("data.txt", "r") as f:
    content = f.read()    # exception here...
# ...still closes the file (calls f.__exit__ automatically)
```

Leaving files open wastes OS resources (file descriptors) and can prevent other processes from accessing the file. The `with` statement uses Python's context manager protocol (`__enter__`/`__exit__`) to make cleanup automatic and exception-safe.

---

## Q2: What is the difference between `f.read()`, `f.readline()`, and `f.readlines()`?

- **`f.read()`**: reads the entire file into one string. Simple, but loads everything into memory — bad for large files.
- **`f.readline()`**: reads one line at a time. Call repeatedly to walk through the file line by line.
- **`f.readlines()`**: reads all lines into a list. Each element includes the trailing `\n`.

For large files, the most memory-efficient approach is iterating directly:
```python
with open("big_file.txt") as f:
    for line in f:          # reads one line at a time
        process(line.strip())
```

This works because file objects are iterators — Python knows to read one line per iteration.

---

## Q3: What is the difference between `"w"` and `"a"` file modes?

- **`"w"` (write)**: **overwrites** the file from scratch. If the file exists, its previous content is deleted before writing begins. If it doesn't exist, it's created.
- **`"a"` (append)**: adds new content to the **end** of the file, preserving existing content. If the file doesn't exist, it's created.

Use `"w"` when you're generating a fresh file each time (reports, exports). Use `"a"` for logs where you want to accumulate entries over time.

There's also `"x"` (exclusive create) — fails with `FileExistsError` if the file already exists. Useful when you must not overwrite an existing file.

---

## Q4: What is `pathlib.Path` and why use it instead of string paths?

`pathlib.Path` is an object that represents a filesystem path. It provides a clean, object-oriented API that works the same across Windows, macOS, and Linux:

```python
from pathlib import Path

p = Path("data") / "reports" / "2024.csv"  # cross-platform path building
p.name      # "2024.csv"
p.stem      # "2024"
p.suffix    # ".csv"
p.parent    # Path("data/reports")
p.exists()  # True/False
```

vs the old string-based approach:
```python
import os
path = os.path.join("data", "reports", "2024.csv")  # clunky
```

Key advantages: readable path construction with `/`, built-in `.exists()`, `.is_file()`, `.glob()`, `.mkdir()`, and `.read_text()` / `.write_text()` shortcuts.

---

## Q5: What does `if __name__ == "__main__":` do and why is it important?

When Python runs a file, it sets `__name__` to `"__main__"`. When a file is *imported*, `__name__` is set to the module name instead.

This guard prevents demo/test code from running when the module is imported:

```python
# mymodule.py
def useful_function():
    return 42

if __name__ == "__main__":
    # Only runs when: python3 mymodule.py
    # Does NOT run when: import mymodule
    print(useful_function())
```

Without this guard, `import mymodule` would execute all the top-level code in the file — including any demo code, slow computations, or side effects. Every module that also serves as a runnable script should use this pattern.

---

## Q6: What is the difference between `__str__` and `__repr__`?

- **`__repr__`**: the *developer-facing* representation. Should ideally be valid Python that could recreate the object. Used in the REPL, logging, and debugging. `repr(obj)` calls it.
- **`__str__`**: the *user-facing* representation. More readable, less technical. `str(obj)` and `print(obj)` call it.

```python
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y
    def __repr__(self):
        return f"Point({self.x!r}, {self.y!r})"   # Point(3, 4)
    def __str__(self):
        return f"({self.x}, {self.y})"              # (3, 4)
```

If you only define `__repr__`, Python uses it as the fallback for `__str__` too. Define both when they should differ.

---

## Q7: What is the `super()` function and when do you use it?

`super()` returns a proxy object that delegates method calls to the **parent class**. It's used in inheritance to call the parent's implementation:

```python
class Animal:
    def __init__(self, name):
        self.name = name

class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)   # call Animal.__init__
        self.breed = breed
```

Without `super().__init__(name)`, the `Dog` instance would never have `self.name` set — the parent's initialization would be skipped entirely.

`super()` is more robust than calling `Animal.__init__(self, name)` directly because it works correctly with multiple inheritance (Python uses the MRO — Method Resolution Order — to determine which parent to call).

---

## Q8: What's wrong with this exception handling code?

```python
try:
    result = process_data(data)
except Exception:
    pass
```

Two problems:

1. **`except Exception: pass` silently swallows all errors.** If `process_data` has a bug — wrong type, KeyError, logic error — you'll never know. The program continues as if nothing happened, with `result` undefined.

2. **Too broad.** Catching `Exception` catches things you probably don't intend to handle (MemoryError, RecursionError, etc.).

The fix:
```python
try:
    result = process_data(data)
except ValueError as e:
    # Handle the specific case you expect and know how to recover from
    print(f"Invalid data: {e}")
    result = default_value
```

Bare `except:` is even worse — it catches `KeyboardInterrupt` and `SystemExit`, which means the user can't even Ctrl+C out of your program.

---

## Q9: What does `json.dump()` vs `json.dumps()` do? What about `json.load()` vs `json.loads()`?

The `s` stands for "string":

- **`json.dump(obj, file)`**: serializes `obj` and writes to a file object
- **`json.dumps(obj)`**: serializes `obj` and returns a **string**

- **`json.load(file)`**: reads from a file object and deserializes
- **`json.loads(string)`**: deserializes from a **string**

```python
import json

data = {"name": "Alice", "age": 30}

# To/from file
with open("data.json", "w") as f:
    json.dump(data, f, indent=2)

with open("data.json") as f:
    loaded = json.load(f)

# To/from string
json_str = json.dumps(data)         # '{"name": "Alice", "age": 30}'
parsed = json.loads(json_str)       # {"name": "Alice", "age": 30}
```

---

## Q10: What is the difference between a class method and a static method?

- **Instance method** (`def method(self, ...)`): receives the instance as `self`. Can access and modify instance state.
- **Class method** (`@classmethod def method(cls, ...)`): receives the class as `cls`. Commonly used as alternative constructors.
- **Static method** (`@staticmethod def method(...)`): receives neither `self` nor `cls`. Just a regular function that lives in the class namespace for organizational purposes.

```python
class Date:
    def __init__(self, year, month, day):
        self.year, self.month, self.day = year, month, day

    def format(self):                          # instance method
        return f"{self.year}-{self.month:02d}-{self.day:02d}"

    @classmethod
    def from_string(cls, date_str):            # alternative constructor
        year, month, day = map(int, date_str.split("-"))
        return cls(year, month, day)           # creates a new instance

    @staticmethod
    def is_leap_year(year):                    # utility — no instance needed
        return year % 4 == 0 and (year % 100 != 0 or year % 400 == 0)
```

---

## Q11: What is EAFP and how does it differ from LBYL?

- **LBYL (Look Before You Leap)**: check conditions before attempting an operation
- **EAFP (Easier to Ask Forgiveness than Permission)**: attempt the operation and handle failures

```python
# LBYL
if "key" in my_dict and isinstance(my_dict["key"], int):
    value = my_dict["key"]

# EAFP (Pythonic)
try:
    value = my_dict["key"]
    assert isinstance(value, int)
except (KeyError, AssertionError):
    value = default
```

Python favors EAFP because:
1. It's often more readable and avoids redundant checks
2. It handles race conditions better (the check and the use are atomic in EAFP)
3. It aligns with Python's duck typing philosophy

That said, `dict.get(key, default)` is often the cleanest solution for simple dictionary access and doesn't require either style explicitly.

---

## Q12: What is `collections.defaultdict` and how does it differ from a regular dict?

A `defaultdict` automatically creates a **default value** for any key that doesn't exist yet, using a factory function you provide:

```python
from collections import defaultdict

# Regular dict
d = {}
d["a"].append(1)   # KeyError: 'a'

# defaultdict
d = defaultdict(list)
d["a"].append(1)   # works — creates [] for "a" automatically
d["b"].append(2)
# {"a": [1], "b": [2]}
```

The factory can be `list`, `int`, `set`, `dict`, or any callable:

```python
word_count = defaultdict(int)
for word in text.split():
    word_count[word] += 1   # no KeyError on first access; int() returns 0
```

The equivalent with a regular dict: `word_count[word] = word_count.get(word, 0) + 1`. Both work — `defaultdict` is just more convenient when you're building collections.
