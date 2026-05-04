# Practice Scenarios: Python — Phase 2 (Core Skills)

---

## Scenario 1: Log File Analyzer

**Context:** Your team's web server writes an Apache-style access log. You need to parse it, extract statistics, and write a summary report.

**Your Task:**
Write a script that reads a log file, parses each line, and produces a summary.

**Requirements:**
- Create a sample log file `access.log` with at least 10 lines in this format:
  `192.168.1.1 - - [2024-01-15] "GET /api/users HTTP/1.1" 200 1234`
- Parse each line to extract: IP, date, method, path, status code, bytes
- Count: total requests, requests per status code, requests per path
- Find: the most-visited path, total bytes served
- Write a formatted report to `log_report.txt`
- Use `pathlib.Path` and context managers throughout

**Hint:** Use `.split()` carefully — the quoted method+path section is in the middle. Use string slicing or `.partition()` to extract the part in quotes.

## Solution

```python
import json
from pathlib import Path

# --- Create sample log file ---
log_lines = [
    '192.168.1.1 - - [2024-01-15] "GET /api/users HTTP/1.1" 200 1524',
    '10.0.0.2 - - [2024-01-15] "POST /api/login HTTP/1.1" 200 342',
    '192.168.1.1 - - [2024-01-15] "GET /api/products HTTP/1.1" 200 8932',
    '10.0.0.5 - - [2024-01-15] "GET /api/users HTTP/1.1" 404 128',
    '192.168.1.3 - - [2024-01-15] "DELETE /api/users/42 HTTP/1.1" 403 64',
    '10.0.0.2 - - [2024-01-15] "GET /api/products HTTP/1.1" 200 8932',
    '192.168.1.1 - - [2024-01-15] "GET /api/orders HTTP/1.1" 500 256',
    '10.0.0.9 - - [2024-01-15] "GET /api/users HTTP/1.1" 200 1524',
    '192.168.1.5 - - [2024-01-15] "PUT /api/users/7 HTTP/1.1" 200 512',
    '10.0.0.2 - - [2024-01-15] "GET /api/users HTTP/1.1" 200 1524',
    '192.168.1.1 - - [2024-01-15] "GET /api/products HTTP/1.1" 200 8932',
    '10.0.0.5 - - [2024-01-15] "POST /api/orders HTTP/1.1" 201 678',
]

log_path = Path("access.log")
log_path.write_text("\n".join(log_lines), encoding="utf-8")
print(f"Created {log_path} with {len(log_lines)} entries")


def parse_log_line(line):
    """Parse a single Apache-style log line into a dict."""
    parts = line.split('"')
    if len(parts) < 3:
        return None
    pre = parts[0].split()
    request = parts[1].split()
    post = parts[2].split()

    if len(pre) < 1 or len(request) < 2 or len(post) < 2:
        return None

    return {
        "ip": pre[0],
        "method": request[0],
        "path": request[1],
        "status": int(post[0]),
        "bytes": int(post[1]),
    }


# --- Parse log ---
entries = []
with open(log_path, "r", encoding="utf-8") as f:
    for line in f:
        line = line.strip()
        if line:
            parsed = parse_log_line(line)
            if parsed:
                entries.append(parsed)

# --- Compute statistics ---
status_counts = {}
path_counts = {}
total_bytes = 0

for entry in entries:
    status = str(entry["status"])
    status_counts[status] = status_counts.get(status, 0) + 1
    path_counts[entry["path"]] = path_counts.get(entry["path"], 0) + 1
    total_bytes += entry["bytes"]

top_path = max(path_counts, key=path_counts.get)

# --- Write report ---
report_path = Path("log_report.txt")
with open(report_path, "w", encoding="utf-8") as f:
    f.write("=== Access Log Report ===\n\n")
    f.write(f"Total requests: {len(entries)}\n")
    f.write(f"Total bytes served: {total_bytes:,}\n")
    f.write(f"Most visited path: {top_path} ({path_counts[top_path]} requests)\n\n")
    f.write("Requests by status code:\n")
    for status in sorted(status_counts):
        f.write(f"  {status}: {status_counts[status]}\n")
    f.write("\nRequests by path:\n")
    for path, count in sorted(path_counts.items(), key=lambda x: -x[1]):
        f.write(f"  {path}: {count}\n")

print(f"Report written to {report_path}")
print(report_path.read_text(encoding="utf-8"))
```

---

## Scenario 2: Class-Based Contact Manager

**Context:** You're building a contact management library to be used in a CLI app. Contacts need to be stored in memory, saved to JSON, and support search and validation.

**Your Task:**
Design a `ContactBook` class with full CRUD operations.

**Requirements:**
- `Contact` class with: `name`, `email`, `phone`, `tags` (list of strings)
  - `__str__` returns a formatted one-liner
  - `__repr__` returns a developer-friendly representation
  - `to_dict()` / `from_dict(cls, data)` for JSON serialization
- `ContactBook` class with:
  - `add(contact)` — raises `ValueError` if email already exists
  - `remove(email)` — raises `KeyError` if not found
  - `find(query)` — case-insensitive search across name, email, and tags
  - `save(path)` / `load(path)` — JSON persistence
  - `__len__` and iteration support

**Hint:** Store contacts in a dict keyed by email for O(1) lookup.

## Solution

```python
import json
from pathlib import Path


class Contact:
    def __init__(self, name, email, phone, tags=None):
        self.name = name
        self.email = email.lower().strip()
        self.phone = phone
        self.tags = tags or []

    def __str__(self):
        tags_str = f" [{', '.join(self.tags)}]" if self.tags else ""
        return f"{self.name} <{self.email}> {self.phone}{tags_str}"

    def __repr__(self):
        return f"Contact(name={self.name!r}, email={self.email!r})"

    def to_dict(self):
        return {
            "name": self.name,
            "email": self.email,
            "phone": self.phone,
            "tags": self.tags,
        }

    @classmethod
    def from_dict(cls, data):
        return cls(data["name"], data["email"], data["phone"], data.get("tags", []))


class ContactBook:
    def __init__(self):
        self._contacts = {}   # {email: Contact}

    def add(self, contact):
        if contact.email in self._contacts:
            raise ValueError(f"Contact with email '{contact.email}' already exists")
        self._contacts[contact.email] = contact

    def remove(self, email):
        email = email.lower().strip()
        if email not in self._contacts:
            raise KeyError(f"No contact with email '{email}'")
        del self._contacts[email]

    def find(self, query):
        query = query.lower()
        results = []
        for contact in self._contacts.values():
            if (query in contact.name.lower()
                    or query in contact.email
                    or any(query in tag.lower() for tag in contact.tags)):
                results.append(contact)
        return results

    def save(self, path):
        data = [c.to_dict() for c in self._contacts.values()]
        with open(path, "w", encoding="utf-8") as f:
            json.dump(data, f, indent=2)

    def load(self, path):
        path = Path(path)
        if not path.exists():
            return
        with open(path, "r", encoding="utf-8") as f:
            data = json.load(f)
        for item in data:
            self.add(Contact.from_dict(item))

    def __len__(self):
        return len(self._contacts)

    def __iter__(self):
        return iter(self._contacts.values())


# --- Demo ---
book = ContactBook()
book.add(Contact("Alice Smith", "alice@example.com", "555-1234", ["work", "python"]))
book.add(Contact("Bob Jones", "bob@example.com", "555-5678", ["personal"]))
book.add(Contact("Carol White", "carol@example.com", "555-9012", ["work"]))

print(f"Book has {len(book)} contacts\n")

# Print all
for contact in book:
    print(contact)

# Search
print("\nSearch 'work':")
for c in book.find("work"):
    print(f"  {c}")

# Save and reload
path = Path("contacts.json")
book.save(path)
print(f"\nSaved to {path}")

book2 = ContactBook()
book2.load(path)
print(f"Reloaded: {len(book2)} contacts")

# Error handling
try:
    book.add(Contact("Duplicate", "alice@example.com", "000-0000"))
except ValueError as e:
    print(f"\nExpected error: {e}")
```

---

## Scenario 3: Config File Processor with Error Handling

**Context:** Your application reads a JSON config file at startup. The config may be missing, malformed, or have invalid values. You need to load it safely, validate it, and fall back to defaults.

**Your Task:**
Build a robust config loading system using custom exceptions.

**Requirements:**
- Define custom exceptions: `ConfigError`, `ConfigMissingError`, `ConfigInvalidError`
- `load_config(path)` — raises appropriate custom exceptions on failure
- `validate_config(data)` — checks required keys and value constraints
- `get_config(path, defaults)` — wraps load+validate, merges with defaults on any error
- Required config keys: `host` (str), `port` (int, 1-65535), `debug` (bool)
- Print clear, actionable error messages

**Hint:** Use `raise NewException(...) from original_exception` to chain exceptions while preserving the original traceback.

## Solution

```python
import json
from pathlib import Path


class ConfigError(Exception):
    """Base class for configuration errors."""


class ConfigMissingError(ConfigError):
    """Raised when the config file does not exist."""


class ConfigInvalidError(ConfigError):
    """Raised when config content is invalid or fails validation."""


def load_config(path):
    """Load JSON config from path. Raises ConfigError subclasses on failure."""
    path = Path(path)
    if not path.exists():
        raise ConfigMissingError(f"Config file not found: {path}")
    try:
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)
    except json.JSONDecodeError as e:
        raise ConfigInvalidError(f"Invalid JSON in {path}: {e.msg} (line {e.lineno})") from e
    except PermissionError:
        raise ConfigError(f"Permission denied reading {path}")


def validate_config(data):
    """Validate config dict. Raises ConfigInvalidError on bad values."""
    required = {"host": str, "port": int, "debug": bool}
    for key, expected_type in required.items():
        if key not in data:
            raise ConfigInvalidError(f"Missing required key: '{key}'")
        if not isinstance(data[key], expected_type):
            raise ConfigInvalidError(
                f"'{key}' must be {expected_type.__name__}, "
                f"got {type(data[key]).__name__}"
            )
    if not (1 <= data["port"] <= 65535):
        raise ConfigInvalidError(f"'port' must be 1-65535, got {data['port']}")
    if not data["host"]:
        raise ConfigInvalidError("'host' cannot be empty")


def get_config(path, defaults):
    """Load and validate config, falling back to defaults on any error."""
    try:
        data = load_config(path)
        validate_config(data)
        print(f"Config loaded from {path}")
        return {**defaults, **data}   # config overrides defaults
    except ConfigMissingError as e:
        print(f"[WARNING] {e} — using defaults")
    except ConfigInvalidError as e:
        print(f"[WARNING] Config invalid: {e} — using defaults")
    except ConfigError as e:
        print(f"[ERROR] Config error: {e} — using defaults")
    return defaults


defaults = {"host": "localhost", "port": 8080, "debug": False, "workers": 4}

# Test 1: valid config
Path("good.json").write_text('{"host": "prod.example.com", "port": 443, "debug": false}')
cfg = get_config("good.json", defaults)
print(f"  -> host={cfg['host']}, port={cfg['port']}, workers={cfg['workers']}\n")

# Test 2: missing file
cfg = get_config("missing.json", defaults)
print(f"  -> using defaults: {cfg}\n")

# Test 3: malformed JSON
Path("bad.json").write_text('{"host": "localhost", port: 8080}')
cfg = get_config("bad.json", defaults)
print(f"  -> using defaults: {cfg}\n")

# Test 4: invalid port
Path("invalid.json").write_text('{"host": "localhost", "port": 99999, "debug": true}')
cfg = get_config("invalid.json", defaults)
print(f"  -> using defaults: {cfg}")
```

---

## Scenario 4: Module-Based Math Utilities

**Context:** You're building a reusable math utilities module for a data science project. The module will be imported by other scripts, so it needs proper `__name__ == "__main__"` guarding and clean imports.

**Your Task:**
Write a module `mathutils.py` and a separate `demo.py` that imports it.

**Requirements:**
- `mathutils.py` must define:
  - `is_prime(n)` — efficient primality test using `int(n**0.5)`
  - `primes_up_to(n)` — returns list of primes up to n (use your is_prime function)
  - `gcd(a, b)` — greatest common divisor using Euclidean algorithm
  - `lcm(a, b)` — least common multiple (hint: `a * b // gcd(a, b)`)
  - `factorial(n)` — recursive factorial with input validation
- A `if __name__ == "__main__":` block that runs self-tests
- `demo.py` imports from `mathutils` and uses `Counter` from `collections` to count how many primes below 1000 end in each digit (1, 3, 7, 9)

**Hint:** `from mathutils import primes_up_to` — then `str(p)[-1]` gives the last digit as a string.

## Solution

```python
# mathutils.py
import sys


def is_prime(n):
    """Return True if n is a prime number."""
    if n < 2:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    for i in range(3, int(n**0.5) + 1, 2):
        if n % i == 0:
            return False
    return True


def primes_up_to(n):
    """Return a list of all prime numbers up to and including n."""
    return [i for i in range(2, n + 1) if is_prime(i)]


def gcd(a, b):
    """Return the greatest common divisor of a and b (Euclidean algorithm)."""
    while b:
        a, b = b, a % b
    return a


def lcm(a, b):
    """Return the least common multiple of a and b."""
    return a * b // gcd(a, b)


def factorial(n):
    """Return n! recursively. Raises ValueError for negative input."""
    if not isinstance(n, int) or n < 0:
        raise ValueError(f"factorial requires a non-negative integer, got {n!r}")
    if n == 0:
        return 1
    return n * factorial(n - 1)


if __name__ == "__main__":
    # Self-tests — only run when executed directly
    assert is_prime(2) and is_prime(17) and not is_prime(1) and not is_prime(15)
    assert primes_up_to(10) == [2, 3, 5, 7]
    assert gcd(48, 18) == 6
    assert lcm(4, 6) == 12
    assert factorial(5) == 120 and factorial(0) == 1
    print("All mathutils tests passed!")
    print(f"Primes up to 50: {primes_up_to(50)}")
```

```python
# demo.py
from collections import Counter
from mathutils import primes_up_to

primes = primes_up_to(1000)
print(f"Primes below 1000: {len(primes)}")

# Last-digit frequency (all primes > 5 end in 1, 3, 7, or 9)
last_digits = Counter(str(p)[-1] for p in primes if p > 5)
print("\nLast-digit distribution (primes > 5):")
for digit in sorted(last_digits):
    print(f"  ...{digit}: {last_digits[digit]} primes")
```

---

## Scenario 5: Custom CSV Report Generator

**Context:** You receive sales data as a CSV file and need to generate a formatted HTML-style text report showing totals, averages, and top performers per region.

**Your Task:**
Read a CSV file, aggregate by region using `defaultdict`, and write a formatted report.

**Requirements:**
- Create `sales.csv` with columns: `date,region,salesperson,product,amount`
- Include at least 15 rows across 3 regions
- Use `csv.DictReader` to read the file
- Group by region using `collections.defaultdict(list)`
- For each region: total sales, average sale, top salesperson (by total)
- Write a clean text report to `sales_report.txt`

**Hint:** To find the top salesperson per region, build a sub-dict of `{name: total}` within each region's data.

## Solution

```python
import csv
from pathlib import Path
from collections import defaultdict

# --- Create sample CSV ---
rows = [
    ["date", "region", "salesperson", "product", "amount"],
    ["2024-01-01", "North", "Alice", "Widget A", "1200"],
    ["2024-01-02", "South", "Bob", "Widget B", "850"],
    ["2024-01-03", "North", "Carol", "Widget A", "2100"],
    ["2024-01-04", "East", "David", "Widget C", "675"],
    ["2024-01-05", "South", "Eve", "Widget A", "1500"],
    ["2024-01-06", "North", "Alice", "Widget B", "980"],
    ["2024-01-07", "East", "Frank", "Widget A", "1350"],
    ["2024-01-08", "South", "Bob", "Widget C", "400"],
    ["2024-01-09", "North", "Carol", "Widget C", "1750"],
    ["2024-01-10", "East", "David", "Widget B", "920"],
    ["2024-01-11", "South", "Eve", "Widget B", "1100"],
    ["2024-01-12", "North", "Alice", "Widget A", "1600"],
    ["2024-01-13", "East", "Frank", "Widget C", "800"],
    ["2024-01-14", "South", "Bob", "Widget A", "1250"],
    ["2024-01-15", "North", "Carol", "Widget B", "2300"],
]

csv_path = Path("sales.csv")
with open(csv_path, "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(rows)

# --- Read and aggregate ---
by_region = defaultdict(list)

with open(csv_path, "r", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        row["amount"] = float(row["amount"])
        by_region[row["region"]].append(row)

# --- Compute stats and write report ---
report_lines = ["=== Regional Sales Report ===\n"]

for region in sorted(by_region):
    sales = by_region[region]
    amounts = [s["amount"] for s in sales]
    total = sum(amounts)
    average = total / len(amounts)

    # Top salesperson
    person_totals = defaultdict(float)
    for s in sales:
        person_totals[s["salesperson"]] += s["amount"]
    top_person = max(person_totals, key=person_totals.get)

    region_report = [
        f"Region: {region}",
        f"  Transactions: {len(sales)}",
        f"  Total sales:  ${total:,.2f}",
        f"  Average sale: ${average:,.2f}",
        f"  Top seller:   {top_person} (${person_totals[top_person]:,.2f})",
    ]
    report_lines.extend(region_report)
    report_lines.append("")

report_path = Path("sales_report.txt")
report_path.write_text("\n".join(report_lines), encoding="utf-8")

print(report_path.read_text(encoding="utf-8"))
```
