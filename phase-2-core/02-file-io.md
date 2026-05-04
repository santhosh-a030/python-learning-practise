# 02: File I/O

## Overview

Almost every real program reads or writes files — configuration, data, logs, reports. Python makes file I/O straightforward with built-in `open()` and the `pathlib` module. The key pattern is the context manager (`with` statement), which ensures files are always properly closed even if an error occurs.

## Key Concepts

- `open(path, mode)` opens a file; always use it as a context manager with `with`
- Modes: `"r"` (read), `"w"` (write, overwrites), `"a"` (append), `"x"` (create new, fails if exists)
- Add `"b"` for binary mode: `"rb"`, `"wb"`
- `pathlib.Path` is the modern way to work with file paths
- `json` module for structured data; `csv` module for tabular data

## Explanation

### The Context Manager Pattern

Always use `with open(...)` instead of manually calling `file.close()`:

```python
# GOOD — file is automatically closed even if an exception occurs
with open("data.txt", "r") as f:
    content = f.read()

# BAD — if an exception occurs before .close(), the file stays open
f = open("data.txt", "r")
content = f.read()
f.close()
```

### Reading Files

```python
# Read entire file as one string
with open("data.txt", "r") as f:
    content = f.read()

# Read line by line (memory-efficient for large files)
with open("data.txt", "r") as f:
    for line in f:
        print(line.strip())   # .strip() removes the trailing \n

# Read all lines into a list
with open("data.txt", "r") as f:
    lines = f.readlines()   # includes \n at end of each line
    lines = [l.strip() for l in lines]  # clean them up
```

### Writing Files

```python
# Write (overwrites if exists, creates if not)
with open("output.txt", "w") as f:
    f.write("Hello\n")
    f.write("World\n")

# Write multiple lines at once
lines = ["line 1", "line 2", "line 3"]
with open("output.txt", "w") as f:
    f.write("\n".join(lines))

# Append to existing file
with open("log.txt", "a") as f:
    f.write("New log entry\n")
```

### Encoding

Always specify encoding for text files, especially if you might have non-ASCII content:

```python
with open("data.txt", "r", encoding="utf-8") as f:
    content = f.read()
```

`utf-8` is the right default in almost all modern cases.

### pathlib.Path

`pathlib` is the modern, object-oriented way to work with paths (replaces `os.path`):

```python
from pathlib import Path

# Create path objects
p = Path("data/file.txt")
home = Path.home()          # /Users/username
cwd = Path.cwd()            # current working directory

# Path operations
p.name          # "file.txt"
p.stem          # "file" (name without extension)
p.suffix        # ".txt"
p.parent        # Path("data")
p.is_file()     # True/False
p.is_dir()      # True/False
p.exists()      # True/False

# Build paths safely (works on all operating systems)
config_path = Path.home() / ".config" / "myapp" / "settings.json"

# Read/write directly from Path objects
text = p.read_text(encoding="utf-8")
p.write_text("content", encoding="utf-8")

# Create directories
Path("output/reports").mkdir(parents=True, exist_ok=True)

# List files
for f in Path(".").glob("*.py"):    # all .py files in current dir
    print(f)

for f in Path(".").rglob("*.py"):   # recursive
    print(f)
```

### Working with JSON

```python
import json

# Write JSON
data = {"name": "Alice", "scores": [90, 85, 92]}
with open("data.json", "w") as f:
    json.dump(data, f, indent=2)

# Read JSON
with open("data.json", "r") as f:
    loaded = json.load(f)

# String conversions (useful for APIs)
json_string = json.dumps(data)          # dict → string
data = json.loads(json_string)          # string → dict
```

### Working with CSV

```python
import csv

# Read CSV
with open("data.csv", "r", newline="") as f:
    reader = csv.DictReader(f)   # uses first row as column names
    for row in reader:
        print(row["name"], row["score"])

# Write CSV
rows = [{"name": "Alice", "score": 90}, {"name": "Bob", "score": 85}]
with open("output.csv", "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "score"])
    writer.writeheader()
    writer.writerows(rows)
```

## Example

```python
# file_io.py — reading, processing, and writing files

import json
from pathlib import Path

# --- Write a JSON config file ---
config = {
    "app_name": "MyApp",
    "version": "1.0.0",
    "database": {
        "host": "localhost",
        "port": 5432,
        "name": "production"
    },
    "features": ["auth", "api", "dashboard"]
}

config_path = Path("config.json")
with open(config_path, "w") as f:
    json.dump(config, f, indent=2)

print(f"Wrote config to {config_path}")

# --- Read it back ---
with open(config_path, "r") as f:
    loaded_config = json.load(f)

db = loaded_config["database"]
print(f"Connecting to {db['host']}:{db['port']}/{db['name']}")

# --- Process a text file ---
# Create a sample log file
log_path = Path("app.log")
log_entries = [
    "2024-01-15 10:00:01 INFO Server started",
    "2024-01-15 10:01:15 INFO User alice logged in",
    "2024-01-15 10:02:30 ERROR Database connection failed",
    "2024-01-15 10:02:31 INFO Retrying connection",
    "2024-01-15 10:02:35 INFO Connection restored",
    "2024-01-15 10:05:00 WARNING High memory usage: 87%",
    "2024-01-15 10:10:00 ERROR Request timeout for /api/data",
]
log_path.write_text("\n".join(log_entries), encoding="utf-8")

# Parse: count by log level
counts = {}
errors = []
with open(log_path, "r", encoding="utf-8") as f:
    for line in f:
        parts = line.strip().split(" ", 3)
        if len(parts) == 4:
            _, _, level, message = parts
            counts[level] = counts.get(level, 0) + 1
            if level == "ERROR":
                errors.append(message)

print("\nLog summary:")
for level, count in sorted(counts.items()):
    print(f"  {level}: {count}")

print("\nErrors:")
for err in errors:
    print(f"  - {err}")

# --- Write a report ---
report_path = Path("report.txt")
with open(report_path, "w", encoding="utf-8") as f:
    f.write("=== Log Analysis Report ===\n\n")
    for level, count in sorted(counts.items()):
        f.write(f"{level}: {count} entries\n")
    f.write(f"\nTotal errors: {len(errors)}\n")

print(f"\nReport written to {report_path}")
```

## Exercise

**Build a simple contact book using JSON.**

Create `contacts.py` that manages contacts stored in a `contacts.json` file:

1. `load_contacts(path)` — loads contacts from JSON file; returns empty list if file doesn't exist
2. `save_contacts(contacts, path)` — saves contacts list to JSON file
3. `add_contact(contacts, name, email, phone)` — appends a new contact dict to the list
4. `find_contact(contacts, name)` — returns the first contact whose name contains the search string (case-insensitive)
5. `list_contacts(contacts)` — prints all contacts formatted nicely

Write a main block that:
- Loads existing contacts (or starts fresh)
- Adds 3–5 new contacts
- Finds and prints a contact by name
- Saves back to the file
- Reads the file again and prints all contacts (to verify the save worked)

**Hint:** Use `Path(path).exists()` before loading. Store contacts as a list of dicts: `[{"name": "...", "email": "...", "phone": "..."}]`.

## What's Next

With file I/O covered, the next topic explores Python's module system — how to organize code across files, use the standard library, and install third-party packages.
