# 01: String Manipulation

## Overview

Strings are one of the most commonly used types in Python — almost every program deals with text. Python's string type has a rich set of built-in methods, and Python 3.6+ introduced f-strings which make formatting clean and readable. Mastering strings pays off immediately in practical work.

## Key Concepts

- Strings are immutable sequences — every "modification" creates a new string
- f-strings (`f"..."`) are the modern way to interpolate values into strings
- String methods like `.split()`, `.join()`, `.strip()`, `.replace()` cover 90% of use cases
- Slicing works the same as lists: `s[start:stop:step]`
- `in` operator checks for substrings: `"py" in "python"` → `True`

## Explanation

### f-Strings (Formatted String Literals)

Introduced in Python 3.6, f-strings are the preferred way to build strings with dynamic values:

```python
name = "Alice"
score = 95.678

print(f"Hello, {name}!")                  # Hello, Alice!
print(f"Score: {score:.2f}")              # Score: 95.68 — format to 2 decimal places
print(f"Score: {score:>10.2f}")           # right-aligned in 10 chars
print(f"{name!r}")                        # 'Alice' — repr() of name
print(f"2 + 2 = {2 + 2}")                # 2 + 2 = 4 — any expression works
print(f"{name.upper()}")                  # ALICE — method calls work too
```

### Common String Methods

```python
s = "  Hello, World!  "

s.strip()          # "Hello, World!" — remove leading/trailing whitespace
s.lstrip()         # remove only leading whitespace
s.rstrip()         # remove only trailing whitespace
s.lower()          # "  hello, world!  "
s.upper()          # "  HELLO, WORLD!  "
s.title()          # "  Hello, World!  "

s = "Hello, World!"
s.replace("World", "Python")  # "Hello, Python!"
s.startswith("Hello")         # True
s.endswith("!")               # True
s.find("World")               # 7 — index of first occurrence, or -1
s.count("l")                  # 3

# Splitting and joining — the power duo
"a,b,c".split(",")            # ["a", "b", "c"]
"one two three".split()       # ["one", "two", "three"] — splits on any whitespace
",".join(["a", "b", "c"])     # "a,b,c"
"\n".join(["line1", "line2"]) # "line1\nline2"

# Checking content
"abc123".isdigit()    # False
"123".isdigit()       # True
"abc".isalpha()       # True
"abc123".isalnum()    # True
```

### Slicing

Strings support the same slicing as lists:

```python
s = "Hello, World!"

s[0]        # "H"
s[-1]       # "!"
s[0:5]      # "Hello"
s[7:]       # "World!"
s[:5]       # "Hello"
s[::2]      # every second character: "Hlo ol!"
s[::-1]     # reversed: "!dlroW ,olleH"
```

### String Formatting Alternatives

You may encounter older code using other formatting styles:

```python
# Old-style % formatting (avoid in new code)
"Hello, %s! You are %d years old." % ("Alice", 30)

# str.format() — Python 2.6+, still common
"Hello, {}! You are {} years old.".format("Alice", 30)
"Hello, {name}!".format(name="Alice")
```

Prefer f-strings for new code — they're faster and easier to read.

### Multiline Strings

```python
message = """
Dear Alice,

This is a multiline
string.
"""
```

Or use `\n` explicitly:
```python
message = "line 1\nline 2\nline 3"
```

### Useful Built-in Functions for Strings

```python
len("hello")          # 5
ord("A")              # 65 — Unicode code point
chr(65)               # "A"
"hello" * 3           # "hellohellohello"
```

## Example

```python
# string_manipulation.py — real-world string processing

# --- Email validation (simplified) ---
def is_valid_email(email):
    """Rough check for valid email format."""
    email = email.strip().lower()
    if "@" not in email:
        return False
    local, _, domain = email.partition("@")
    return bool(local) and "." in domain

emails = ["alice@example.com", "bad-email", "  BOB@GMAIL.COM  ", "@nope.com"]
for email in emails:
    status = "valid" if is_valid_email(email) else "invalid"
    print(f"{email!r:30} -> {status}")

# --- Text statistics ---
text = """
Python is a high-level, general-purpose programming language.
Its design philosophy emphasizes code readability.
Python is dynamically typed and garbage-collected.
"""

lines = text.strip().split("\n")
words = text.split()
unique_words = {w.lower().strip(".,") for w in words}

print(f"\nText stats:")
print(f"  Lines: {len(lines)}")
print(f"  Words: {len(words)}")
print(f"  Unique words: {len(unique_words)}")
print(f"  Characters: {len(text)}")

# --- String building ---
csv_data = [
    ("Alice", 30, "Engineering"),
    ("Bob", 25, "Marketing"),
    ("Carol", 35, "Finance"),
]

header = f"{'Name':<10} {'Age':>4} {'Department':<15}"
separator = "-" * len(header)
print(f"\n{header}")
print(separator)
for name, age, dept in csv_data:
    print(f"{name:<10} {age:>4} {dept:<15}")

# --- Parsing a config-like string ---
config_text = "host=localhost;port=5432;dbname=mydb;user=admin"
config = {}
for pair in config_text.split(";"):
    key, value = pair.split("=")
    config[key] = value

print(f"\nParsed config: {config}")
print(f"Connecting to {config['host']}:{config['port']}/{config['dbname']}")
```

## Exercise

**Build a text formatter and analyzer.**

Create `text_tools.py` with these functions:

1. `word_count(text)` — returns a dict mapping each unique word (lowercased, stripped of punctuation) to its count
2. `truncate(text, max_len, suffix="...")` — returns the text truncated to `max_len` characters, adding `suffix` if truncated
3. `to_snake_case(name)` — converts a CamelCase or space-separated name to snake_case (e.g., `"HelloWorld"` → `"hello_world"`, `"My Function Name"` → `"my_function_name"`)
4. `mask_email(email)` — returns the email with the local part partially masked (e.g., `"alice@example.com"` → `"al***@example.com"`)

Then write code that calls each function with several test inputs and prints the results.

**Hint for snake_case:** Split on spaces first, then handle CamelCase by checking if each character is uppercase.

## What's Next

With strings mastered, the next topic covers file I/O — reading and writing data to disk, which brings your programs to life with persistent data.
