# Code Challenges: Python — Phase 1 (Foundations)

---

## Challenge 1 (Level 1): Temperature Converter

**Problem:**
Write a function `convert_temp(value, from_unit, to_unit)` that converts between Celsius (`"C"`), Fahrenheit (`"F"`), and Kelvin (`"K"`). Use the formulas from your learning materials and type conversions to return a float.

**Starter Code:**
```python
def convert_temp(value, from_unit, to_unit):
    # Convert to Celsius first, then to target unit
    pass

# Test cases
print(convert_temp(100, "C", "F"))   # 212.0
print(convert_temp(32, "F", "C"))    # 0.0
print(convert_temp(0, "C", "K"))     # 273.15
print(convert_temp(373.15, "K", "C")) # 100.0
```

**Expected Output:**
```
212.0
0.0
273.15
100.0
```

## Solution

```python
def convert_temp(value, from_unit, to_unit):
    """Convert temperature between C, F, and K."""
    # Step 1: convert to Celsius
    if from_unit == "C":
        celsius = float(value)
    elif from_unit == "F":
        celsius = (value - 32) * 5 / 9
    elif from_unit == "K":
        celsius = value - 273.15
    else:
        return None   # unknown unit

    # Step 2: convert from Celsius to target
    if to_unit == "C":
        return celsius
    elif to_unit == "F":
        return celsius * 9 / 5 + 32
    elif to_unit == "K":
        return celsius + 273.15
    else:
        return None


print(convert_temp(100, "C", "F"))    # 212.0
print(convert_temp(32, "F", "C"))     # 0.0
print(convert_temp(0, "C", "K"))      # 273.15
print(convert_temp(373.15, "K", "C")) # 100.0
print(convert_temp(98.6, "F", "C"))   # 37.0
```

**Key Takeaway:** Using Celsius as an intermediate "hub" unit avoids writing a conversion function for every pair. This is the hub-and-spoke pattern — convert *to* a common form first, then *from* it.

---

## Challenge 2 (Level 1): FizzBuzz with Counts

**Problem:**
Write a function `fizzbuzz_report(n)` that runs FizzBuzz from 1 to `n` and returns a dict with the counts of how many times "Fizz", "Buzz", "FizzBuzz", and plain numbers appeared.

**Starter Code:**
```python
def fizzbuzz_report(n):
    counts = {"Fizz": 0, "Buzz": 0, "FizzBuzz": 0, "number": 0}
    # your code here
    return counts

print(fizzbuzz_report(20))
```

**Expected Output:**
```
{'Fizz': 6, 'Buzz': 3, 'FizzBuzz': 1, 'number': 10}
```

## Solution

```python
def fizzbuzz_report(n):
    """Run FizzBuzz 1..n and return counts of each category."""
    counts = {"Fizz": 0, "Buzz": 0, "FizzBuzz": 0, "number": 0}
    for i in range(1, n + 1):
        if i % 15 == 0:
            counts["FizzBuzz"] += 1
        elif i % 3 == 0:
            counts["Fizz"] += 1
        elif i % 5 == 0:
            counts["Buzz"] += 1
        else:
            counts["number"] += 1
    return counts


print(fizzbuzz_report(20))
# {'Fizz': 6, 'Buzz': 3, 'FizzBuzz': 1, 'number': 10}
print(fizzbuzz_report(100))
# {'Fizz': 27, 'Buzz': 14, 'FizzBuzz': 6, 'number': 53}
```

**Key Takeaway:** Check `% 15` before `% 3` and `% 5` — because 15 is divisible by both, checking it first prevents false matches.

---

## Challenge 3 (Level 2): Running Statistics

**Problem:**
Write a function `running_stats(numbers)` that processes a list of numbers and returns a dict with: `min`, `max`, `sum`, `count`, and `average`. Then write a second function `update_stats(stats, new_value)` that updates an existing stats dict with a new value — without re-processing the whole list.

**Starter Code:**
```python
def running_stats(numbers):
    pass

def update_stats(stats, new_value):
    pass

stats = running_stats([10, 20, 30, 40, 50])
print(stats)
update_stats(stats, 100)
print(stats)
```

**Expected Output:**
```
{'min': 10, 'max': 50, 'sum': 150, 'count': 5, 'average': 30.0}
{'min': 10, 'max': 100, 'sum': 250, 'count': 6, 'average': 41.666...}
```

## Solution

```python
def running_stats(numbers):
    """Compute statistics for a list of numbers."""
    if not numbers:
        return {"min": None, "max": None, "sum": 0, "count": 0, "average": None}
    total = sum(numbers)
    count = len(numbers)
    return {
        "min": min(numbers),
        "max": max(numbers),
        "sum": total,
        "count": count,
        "average": total / count,
    }


def update_stats(stats, new_value):
    """Update stats dict in-place with one new value."""
    stats["count"] += 1
    stats["sum"] += new_value
    stats["average"] = stats["sum"] / stats["count"]
    if stats["min"] is None or new_value < stats["min"]:
        stats["min"] = new_value
    if stats["max"] is None or new_value > stats["max"]:
        stats["max"] = new_value


stats = running_stats([10, 20, 30, 40, 50])
print(stats)
update_stats(stats, 100)
print(stats)
```

**Key Takeaway:** Tracking `sum` and `count` separately lets you compute a running average efficiently — without re-summing the list every time.

---

## Challenge 4 (Level 2): Inventory Manager

**Problem:**
Build a small inventory management system. Write functions to add items, remove items, search by name, and print a formatted inventory report. Use a list of dicts as your data store.

**Starter Code:**
```python
inventory = []

def add_item(inventory, name, quantity, price):
    """Add a new item or increase quantity if it already exists."""
    pass

def remove_item(inventory, name, quantity):
    """Reduce quantity. Remove item from list if quantity reaches 0."""
    pass

def search(inventory, query):
    """Return all items whose name contains query (case-insensitive)."""
    pass

def print_inventory(inventory):
    """Print a formatted table of all items and total value."""
    pass
```

**Expected Behavior:**
- Adding "Apple" twice should increase quantity, not duplicate the entry
- Removing more than available should cap at 0 and remove the item
- Search should be case-insensitive partial match

## Solution

```python
inventory = []


def add_item(inventory, name, quantity, price):
    """Add item or update quantity if name already exists."""
    for item in inventory:
        if item["name"].lower() == name.lower():
            item["quantity"] += quantity
            return
    inventory.append({"name": name, "quantity": quantity, "price": price})


def remove_item(inventory, name, quantity):
    """Remove quantity of item; remove entry if quantity reaches 0."""
    for i, item in enumerate(inventory):
        if item["name"].lower() == name.lower():
            item["quantity"] -= quantity
            if item["quantity"] <= 0:
                inventory.pop(i)
            return
    print(f"Item '{name}' not found in inventory.")


def search(inventory, query):
    """Return items matching query (case-insensitive partial match)."""
    return [item for item in inventory if query.lower() in item["name"].lower()]


def print_inventory(inventory):
    """Print a formatted inventory table."""
    if not inventory:
        print("Inventory is empty.")
        return
    print(f"\n{'Item':<15} {'Qty':>5} {'Price':>8} {'Value':>10}")
    print("-" * 42)
    total_value = 0
    for item in sorted(inventory, key=lambda x: x["name"]):
        value = item["quantity"] * item["price"]
        total_value += value
        print(f"{item['name']:<15} {item['quantity']:>5} ${item['price']:>7.2f} ${value:>9.2f}")
    print("-" * 42)
    print(f"{'TOTAL VALUE':>30} ${total_value:>9.2f}")


# Demo
add_item(inventory, "Apple", 50, 0.30)
add_item(inventory, "Banana", 30, 0.25)
add_item(inventory, "Apple", 20, 0.30)   # increases existing Apple qty
add_item(inventory, "Cherry", 100, 1.50)

print_inventory(inventory)

remove_item(inventory, "banana", 30)   # case-insensitive
print_inventory(inventory)

results = search(inventory, "a")
print(f"\nSearch 'a': {[r['name'] for r in results]}")
```

**Key Takeaway:** Iterating with `enumerate()` gives you the index needed to remove items from a list mid-loop. Returning early once a match is found (using `return`) prevents duplicate processing.

---

## Challenge 5 (Level 3): Caesar Cipher

**Problem:**
Implement a Caesar cipher that can both encrypt and decrypt text. The cipher shifts each letter by a given amount, wrapping around the alphabet. Non-letter characters (spaces, punctuation, numbers) are left unchanged.

**Requirements:**
- `encrypt(text, shift)`: shifts each letter forward by `shift` positions
- `decrypt(text, shift)`: reverses the encryption
- Preserve case (uppercase stays uppercase, lowercase stays lowercase)
- Non-letters pass through unchanged
- Use `ord()` and `chr()` to work with character codes

**Starter Code:**
```python
def encrypt(text, shift):
    pass

def decrypt(text, shift):
    pass

msg = "Hello, World! Python is great."
encrypted = encrypt(msg, 13)
print(encrypted)
print(decrypt(encrypted, 13))
```

**Expected Output:**
```
Uryyb, Jbeyq! Clguba vf terng.
Hello, World! Python is great.
```

## Solution

```python
def shift_char(char, shift):
    """Shift a single character by shift positions within its case."""
    if char.isalpha():
        # Determine the base: 'A' for uppercase, 'a' for lowercase
        base = ord('A') if char.isupper() else ord('a')
        # Shift within the 26-letter alphabet using modulo
        return chr((ord(char) - base + shift) % 26 + base)
    return char   # non-letters pass through unchanged


def encrypt(text, shift):
    """Encrypt text using Caesar cipher with the given shift."""
    return "".join(shift_char(c, shift) for c in text)


def decrypt(text, shift):
    """Decrypt Caesar cipher text by shifting in reverse."""
    return encrypt(text, -shift)   # decryption is just negative shift


msg = "Hello, World! Python is great."
encrypted = encrypt(msg, 13)
print(encrypted)           # Uryyb, Jbeyq! Clguba vf terng.
print(decrypt(encrypted, 13))  # Hello, World! Python is great.

# Test with different shift
print(encrypt("ABC xyz", 3))  # DEF abc
print(decrypt("DEF abc", 3))  # ABC xyz
```

**Key Takeaway:** `ord()` converts a character to its Unicode code point, `chr()` converts back. The expression `(ord(char) - base + shift) % 26 + base` is the key: subtracting `base` normalizes to 0–25, `% 26` handles wrap-around, and adding `base` back restores to the correct ASCII range.

---

## Challenge 6 (Level 3): Inventory + Statistics + Search Combined

**Problem:**
Build a product catalog that combines collections, functions, and control flow. The system should load a hardcoded catalog, filter products by category and price range, compute category statistics, and find the best value product (highest rating-to-price ratio).

**Requirements:**
- Catalog: list of dicts with `name`, `category`, `price`, `rating` (1.0–5.0)
- `filter_products(catalog, category=None, max_price=None, min_rating=None)`: returns filtered list
- `category_stats(catalog)`: returns dict of `{category: {"count": n, "avg_price": f, "avg_rating": f}}`
- `best_value(catalog)`: returns the product with the highest `rating / price` ratio
- All functions must handle an empty list gracefully

## Solution

```python
catalog = [
    {"name": "Python Book", "category": "books", "price": 35.00, "rating": 4.8},
    {"name": "Keyboard", "category": "electronics", "price": 89.99, "rating": 4.5},
    {"name": "Notebook", "category": "stationery", "price": 4.99, "rating": 4.2},
    {"name": "Headphones", "category": "electronics", "price": 149.99, "rating": 4.7},
    {"name": "JS Book", "category": "books", "price": 29.00, "rating": 4.3},
    {"name": "Pen Set", "category": "stationery", "price": 12.50, "rating": 4.6},
    {"name": "Monitor", "category": "electronics", "price": 399.99, "rating": 4.9},
    {"name": "Desk Lamp", "category": "electronics", "price": 45.00, "rating": 4.1},
]


def filter_products(catalog, category=None, max_price=None, min_rating=None):
    """Filter catalog by optional criteria."""
    results = catalog
    if category is not None:
        results = [p for p in results if p["category"] == category]
    if max_price is not None:
        results = [p for p in results if p["price"] <= max_price]
    if min_rating is not None:
        results = [p for p in results if p["rating"] >= min_rating]
    return results


def category_stats(catalog):
    """Compute count, avg_price, avg_rating per category."""
    if not catalog:
        return {}
    categories = {p["category"] for p in catalog}
    stats = {}
    for cat in categories:
        items = [p for p in catalog if p["category"] == cat]
        stats[cat] = {
            "count": len(items),
            "avg_price": round(sum(p["price"] for p in items) / len(items), 2),
            "avg_rating": round(sum(p["rating"] for p in items) / len(items), 2),
        }
    return stats


def best_value(catalog):
    """Return the product with the highest rating-to-price ratio."""
    if not catalog:
        return None
    return max(catalog, key=lambda p: p["rating"] / p["price"])


# Filter: electronics under $200
affordable_electronics = filter_products(catalog, category="electronics", max_price=200)
print("Affordable electronics:")
for p in affordable_electronics:
    print(f"  {p['name']}: ${p['price']} (rating: {p['rating']})")

# Stats
print("\nCategory stats:")
for cat, stats in sorted(category_stats(catalog).items()):
    print(f"  {cat}: {stats['count']} items, avg ${stats['avg_price']}, avg rating {stats['avg_rating']}")

# Best value
bv = best_value(catalog)
print(f"\nBest value: {bv['name']} (${bv['price']}, rating {bv['rating']}, ratio {bv['rating']/bv['price']:.4f})")
```

**Key Takeaway:** Breaking the problem into small, single-purpose functions makes each part testable and the overall solution easy to reason about. Each function does one thing well.
