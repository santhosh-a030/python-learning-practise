# Code Challenges: Python — Phase 2 (Core Skills)

---

## Challenge 1 (Level 1): String Cleanup Pipeline

**Problem:**
Write a function `clean_text(text)` that applies a series of string transformations and returns the result. This simulates normalizing user-submitted data before storing it.

**Transformations (in order):**
1. Strip leading/trailing whitespace
2. Collapse multiple spaces into one (hint: `" ".join(text.split())`)
3. Convert to title case (first letter of each word capitalized)
4. Replace `&` with `"and"`
5. Remove any characters that aren't letters, digits, spaces, commas, or periods

**Starter Code:**
```python
def clean_text(text):
    pass

print(clean_text("  hello   WORLD  "))          # Hello World
print(clean_text("  python & data   science!")) # Python And Data Science
print(clean_text("alice,  bob,   carol"))        # Alice, Bob, Carol
```

**Expected Output:**
```
Hello World
Python And Data Science
Alice, Bob, Carol
```

## Solution

```python
def clean_text(text):
    """Normalize a text string through a pipeline of transformations."""
    text = text.strip()
    text = " ".join(text.split())      # collapse multiple spaces
    text = text.title()                # title case
    text = text.replace("&", "And")   # & -> And
    # Keep only letters, digits, spaces, commas, periods
    text = "".join(c for c in text if c.isalnum() or c in " ,.")
    return text


print(clean_text("  hello   WORLD  "))           # Hello World
print(clean_text("  python & data   science!"))  # Python And Data Science
print(clean_text("alice,  bob,   carol"))         # Alice, Bob, Carol
print(clean_text("  $pecial ch@rs!!!  "))         # Pecial Chrs
```

**Key Takeaway:** Chaining string operations in a clear sequence is cleaner than one complex regex. Each step is readable and independently testable.

---

## Challenge 2 (Level 1): JSON Config Reader

**Problem:**
Write a function `read_setting(config_path, key, default=None)` that safely reads a single setting from a JSON config file. If the file doesn't exist, the JSON is malformed, or the key is missing, it should return `default` without raising an exception.

**Starter Code:**
```python
import json
from pathlib import Path

def read_setting(config_path, key, default=None):
    pass

# Setup
Path("app.json").write_text('{"theme": "dark", "font_size": 14}')
Path("broken.json").write_text('not valid json')

print(read_setting("app.json", "theme"))          # dark
print(read_setting("app.json", "missing", "N/A")) # N/A
print(read_setting("broken.json", "theme"))       # None
print(read_setting("gone.json", "theme", "light"))# light
```

**Expected Output:**
```
dark
N/A
None
light
```

## Solution

```python
import json
from pathlib import Path


def read_setting(config_path, key, default=None):
    """Read one setting from a JSON config file; return default on any error."""
    path = Path(config_path)
    if not path.exists():
        return default
    try:
        with open(path, "r", encoding="utf-8") as f:
            data = json.load(f)
        return data.get(key, default)
    except (json.JSONDecodeError, OSError):
        return default


Path("app.json").write_text('{"theme": "dark", "font_size": 14}')
Path("broken.json").write_text('not valid json')

print(read_setting("app.json", "theme"))           # dark
print(read_setting("app.json", "missing", "N/A")) # N/A
print(read_setting("broken.json", "theme"))        # None
print(read_setting("gone.json", "theme", "light")) # light
```

**Key Takeaway:** Functions that interact with external resources (files, network) should almost always have a default/fallback path. Callers get a usable value; the error is handled at the right level.

---

## Challenge 3 (Level 2): Bank Account with Transaction History

**Problem:**
Build a `BankAccount` class as described in your OOP topic file. Then extend it with a `SavingsAccount` subclass. All money amounts must be formatted as `$1,234.56`.

**Requirements:**
- `BankAccount(owner, balance=0.0)`: initial balance, owner name
- `deposit(amount)`: add funds, raise `ValueError` if `amount <= 0`
- `withdraw(amount)`: deduct funds, raise `ValueError` if insufficient or `amount <= 0`
- `balance` property (read-only)
- `transaction_history`: list of strings like `"Deposit: $100.00"` / `"Withdrawal: $50.00"`
- `__str__`: e.g., `"Alice's account: $1,234.56"`
- `SavingsAccount(owner, balance, interest_rate)`: inherits everything, adds `add_interest()` which deposits `balance * interest_rate`

**Starter Code:**
```python
class BankAccount:
    pass

class SavingsAccount(BankAccount):
    pass
```

## Solution

```python
class BankAccount:
    def __init__(self, owner, balance=0.0):
        self._owner = owner
        self._balance = float(balance)
        self.transaction_history = []

    @property
    def balance(self):
        return self._balance

    def deposit(self, amount):
        if amount <= 0:
            raise ValueError(f"Deposit amount must be positive, got {amount}")
        self._balance += amount
        self.transaction_history.append(f"Deposit: ${amount:,.2f}")

    def withdraw(self, amount):
        if amount <= 0:
            raise ValueError(f"Withdrawal amount must be positive, got {amount}")
        if amount > self._balance:
            raise ValueError(
                f"Insufficient funds: tried to withdraw ${amount:,.2f} "
                f"from balance of ${self._balance:,.2f}"
            )
        self._balance -= amount
        self.transaction_history.append(f"Withdrawal: ${amount:,.2f}")

    def __str__(self):
        return f"{self._owner}'s account: ${self._balance:,.2f}"

    def print_history(self):
        print(f"\nTransaction history for {self._owner}:")
        for entry in self.transaction_history:
            print(f"  {entry}")
        print(f"  Balance: ${self._balance:,.2f}")


class SavingsAccount(BankAccount):
    def __init__(self, owner, balance=0.0, interest_rate=0.05):
        super().__init__(owner, balance)
        self.interest_rate = interest_rate

    def add_interest(self):
        interest = self._balance * self.interest_rate
        self.deposit(interest)
        self.transaction_history[-1] = f"Interest ({self.interest_rate:.0%}): ${interest:,.2f}"


# Demo
checking = BankAccount("Alice", 500)
checking.deposit(1200)
checking.withdraw(300)
print(checking)
checking.print_history()

savings = SavingsAccount("Bob", 10000, interest_rate=0.04)
savings.deposit(5000)
savings.add_interest()
print(f"\n{savings}")
savings.print_history()

# Error handling
try:
    checking.withdraw(10000)
except ValueError as e:
    print(f"\nError: {e}")
```

**Key Takeaway:** The `@property` decorator makes `balance` read-only from outside the class without changing the call syntax (`account.balance` not `account.balance()`). The `_balance` naming convention signals "internal use."

---

## Challenge 4 (Level 2): Word Frequency CLI Tool

**Problem:**
Write a script that accepts a text filename as a command-line argument (`sys.argv`), reads the file, and prints the top 10 most common words using `collections.Counter`. The script should gracefully handle missing arguments and missing files.

**Requirements:**
- Use `sys.argv` to get the filename
- If no filename given: print usage and exit with `sys.exit(1)`
- If file not found: print error and exit
- Normalize words: lowercase, strip punctuation `.,!?;:'"()-`
- Exclude words shorter than 3 characters
- Use `Counter.most_common(10)` for the top 10
- Print a bar chart using `#` characters

**Starter Code:**
```python
import sys
from collections import Counter
from pathlib import Path

# your code here
```

## Solution

```python
import sys
from collections import Counter
from pathlib import Path

if len(sys.argv) < 2:
    print(f"Usage: python3 {sys.argv[0]} <filename>")
    sys.exit(1)

path = Path(sys.argv[1])
if not path.exists():
    print(f"Error: File '{path}' not found.")
    sys.exit(1)

text = path.read_text(encoding="utf-8")

# Normalize: lowercase, strip punctuation, filter short words
words = [
    word.strip(".,!?;:'\"()-").lower()
    for word in text.split()
]
words = [w for w in words if len(w) >= 3]

freq = Counter(words)
top10 = freq.most_common(10)

print(f"\nTop words in '{path.name}':\n")
max_count = top10[0][1] if top10 else 1
bar_width = 30

for word, count in top10:
    bar_len = int(count / max_count * bar_width)
    bar = "#" * bar_len
    print(f"  {word:<15} {bar:<30} {count}")

print(f"\nTotal words: {len(words):,} | Unique: {len(freq):,}")
```

To test: create a text file and run `python3 solution.py myfile.txt`.

**Key Takeaway:** `Counter.most_common(n)` does the heavy lifting — sorting a frequency dict manually would take several more lines. The standard library often has exactly what you need.

---

## Challenge 5 (Level 3): Multi-Exception File Processor

**Problem:**
Write a function `process_records(filepath)` that reads a CSV file of numeric records, computes statistics, and handles every failure mode with a specific custom exception. The caller should be able to distinguish between "file not found", "parse error on line N", and "insufficient data".

**Custom Exceptions Required:**
- `ProcessingError(Exception)`: base
- `FileLoadError(ProcessingError)`: file not found or unreadable
- `ParseError(ProcessingError)`: bad data format; store `line_number` and `raw_line`
- `InsufficientDataError(ProcessingError)`: fewer than 3 valid records

**The CSV format is:** `id,value` (one per line, value must be a positive float)

**Expected Behavior:**
- Valid rows accumulate
- Invalid rows raise `ParseError` which the caller catches and logs, then continues
- After processing, if < 3 rows are valid, raise `InsufficientDataError`
- Returns `{"count": n, "min": f, "max": f, "average": f}`

## Solution

```python
import csv
from pathlib import Path


class ProcessingError(Exception):
    """Base class for record processing errors."""


class FileLoadError(ProcessingError):
    """Raised when the file cannot be read."""


class ParseError(ProcessingError):
    """Raised for a malformed record."""
    def __init__(self, line_number, raw_line, reason):
        self.line_number = line_number
        self.raw_line = raw_line
        super().__init__(f"Line {line_number}: {reason} (got: {raw_line!r})")


class InsufficientDataError(ProcessingError):
    """Raised when there are fewer than 3 valid records."""
    def __init__(self, count):
        super().__init__(f"Need at least 3 valid records, got {count}")


def process_records(filepath):
    """
    Read a CSV of (id, value) records and return statistics.
    Raises ProcessingError subclasses on failure.
    """
    path = Path(filepath)
    try:
        lines = path.read_text(encoding="utf-8").splitlines()
    except FileNotFoundError:
        raise FileLoadError(f"File not found: {path}")
    except OSError as e:
        raise FileLoadError(f"Cannot read {path}: {e}") from e

    values = []
    skip_header = True

    for line_number, line in enumerate(lines, 1):
        if skip_header:
            skip_header = False
            continue
        line = line.strip()
        if not line:
            continue

        parts = line.split(",")
        if len(parts) != 2:
            raise ParseError(line_number, line, "expected 'id,value' format")

        _, raw_value = parts
        try:
            value = float(raw_value)
        except ValueError:
            raise ParseError(line_number, line, f"'{raw_value}' is not a valid number")

        if value <= 0:
            raise ParseError(line_number, line, f"value must be positive, got {value}")

        values.append(value)

    if len(values) < 3:
        raise InsufficientDataError(len(values))

    return {
        "count": len(values),
        "min": min(values),
        "max": max(values),
        "average": sum(values) / len(values),
    }


# --- Demo ---
# Valid file
Path("records.csv").write_text("id,value\n1,10.5\n2,20.0\n3,15.75\n4,8.25\n")
# File with a bad row
Path("bad_records.csv").write_text("id,value\n1,10.5\n2,not_a_number\n3,15.0\n")
# Too few records
Path("tiny.csv").write_text("id,value\n1,5.0\n2,10.0\n")

for fname in ["records.csv", "bad_records.csv", "tiny.csv", "missing.csv"]:
    print(f"\nProcessing {fname}:")
    try:
        result = process_records(fname)
        print(f"  Results: {result}")
    except FileLoadError as e:
        print(f"  [FileLoadError] {e}")
    except ParseError as e:
        print(f"  [ParseError] {e}")
    except InsufficientDataError as e:
        print(f"  [InsufficientDataError] {e}")
```

**Key Takeaway:** Custom exceptions make code self-documenting — the exception type itself tells you *what went wrong*. Callers can catch the specific type they know how to handle and let others propagate.

---

## Challenge 6 (Level 3): OOP Inheritance + File Persistence

**Problem:**
Build a `Shape` class hierarchy that supports area and perimeter calculations, serializes to/from JSON, and can manage a collection of shapes stored in a file.

**Classes Required:**
- `Shape` (abstract base): `name`, `color`; abstract `area()` and `perimeter()` methods; `to_dict()` and `from_dict(cls, data)` class method
- `Circle(Shape)`: radius
- `Rectangle(Shape)`: width, height
- `Triangle(Shape)`: a, b, c (three sides); area via Heron's formula
- `ShapeCollection`: holds a list of shapes, `add(shape)`, `save(path)`, `load(path)`, `summary()` (prints a table)

**Hint for Heron's formula:** `s = (a + b + c) / 2; area = (s*(s-a)*(s-b)*(s-c))**0.5`

## Solution

```python
import json
import math
from pathlib import Path


class Shape:
    def __init__(self, color="black"):
        self.color = color

    @property
    def name(self):
        return type(self).__name__

    def area(self):
        raise NotImplementedError

    def perimeter(self):
        raise NotImplementedError

    def to_dict(self):
        raise NotImplementedError

    @classmethod
    def from_dict(cls, data):
        """Reconstruct a Shape from a dict (dispatch by type name)."""
        type_map = {"Circle": Circle, "Rectangle": Rectangle, "Triangle": Triangle}
        shape_cls = type_map.get(data["type"])
        if shape_cls is None:
            raise ValueError(f"Unknown shape type: {data['type']}")
        return shape_cls._from_dict(data)

    def __str__(self):
        return (f"{self.name}({self.color}): "
                f"area={self.area():.2f}, perimeter={self.perimeter():.2f}")


class Circle(Shape):
    def __init__(self, radius, color="black"):
        super().__init__(color)
        self.radius = radius

    def area(self):
        return math.pi * self.radius ** 2

    def perimeter(self):
        return 2 * math.pi * self.radius

    def to_dict(self):
        return {"type": "Circle", "color": self.color, "radius": self.radius}

    @classmethod
    def _from_dict(cls, data):
        return cls(data["radius"], data["color"])


class Rectangle(Shape):
    def __init__(self, width, height, color="black"):
        super().__init__(color)
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def perimeter(self):
        return 2 * (self.width + self.height)

    def to_dict(self):
        return {"type": "Rectangle", "color": self.color,
                "width": self.width, "height": self.height}

    @classmethod
    def _from_dict(cls, data):
        return cls(data["width"], data["height"], data["color"])


class Triangle(Shape):
    def __init__(self, a, b, c, color="black"):
        super().__init__(color)
        self.a, self.b, self.c = a, b, c

    def area(self):
        s = (self.a + self.b + self.c) / 2
        return (s * (s - self.a) * (s - self.b) * (s - self.c)) ** 0.5

    def perimeter(self):
        return self.a + self.b + self.c

    def to_dict(self):
        return {"type": "Triangle", "color": self.color,
                "a": self.a, "b": self.b, "c": self.c}

    @classmethod
    def _from_dict(cls, data):
        return cls(data["a"], data["b"], data["c"], data["color"])


class ShapeCollection:
    def __init__(self):
        self._shapes = []

    def add(self, shape):
        self._shapes.append(shape)

    def save(self, path):
        data = [s.to_dict() for s in self._shapes]
        with open(path, "w") as f:
            json.dump(data, f, indent=2)

    def load(self, path):
        with open(path) as f:
            data = json.load(f)
        self._shapes = [Shape.from_dict(d) for d in data]

    def summary(self):
        print(f"\n{'Shape':<12} {'Color':<10} {'Area':>10} {'Perimeter':>12}")
        print("-" * 47)
        for s in self._shapes:
            print(f"{s.name:<12} {s.color:<10} {s.area():>10.2f} {s.perimeter():>12.2f}")
        total_area = sum(s.area() for s in self._shapes)
        print(f"\nTotal area: {total_area:.2f}")


# Demo
col = ShapeCollection()
col.add(Circle(5, "red"))
col.add(Rectangle(4, 6, "blue"))
col.add(Triangle(3, 4, 5, "green"))
col.add(Circle(2.5, "yellow"))

col.summary()

path = Path("shapes.json")
col.save(path)
print(f"\nSaved to {path}")

col2 = ShapeCollection()
col2.load(path)
print("Reloaded collection:")
col2.summary()
```

**Key Takeaway:** The `from_dict` dispatch pattern (using a `type_map` dict) is cleaner than a long `if/elif` chain and makes adding new shape types easy. Serialization logic belongs in the class, not scattered across the codebase.
