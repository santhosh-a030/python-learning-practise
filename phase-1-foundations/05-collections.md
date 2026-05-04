# 05: Collections

## Overview

Python has four built-in collection types that store multiple values: lists (ordered, mutable), tuples (ordered, immutable), dictionaries (key-value pairs), and sets (unordered, unique values). Choosing the right collection for the job leads to cleaner, faster code.

## Key Concepts

- **List**: ordered, mutable, allows duplicates — `[1, 2, 3]`
- **Tuple**: ordered, immutable, allows duplicates — `(1, 2, 3)`
- **Dict**: key-value pairs, keys must be unique and hashable — `{"a": 1}`
- **Set**: unordered, unique elements only — `{1, 2, 3}`
- All four support `len()`, `in` operator, and iteration with `for`

## Explanation

### Lists

The workhorse of Python. Ordered and mutable — you can add, remove, and change items.

```python
fruits = ["apple", "banana", "cherry"]

# Indexing — starts at 0
fruits[0]       # "apple"
fruits[-1]      # "cherry" (negative indexes from the end)

# Slicing — fruits[start:stop:step]
fruits[0:2]     # ["apple", "banana"] (stop is exclusive)
fruits[::-1]    # reversed

# Modifying
fruits.append("date")          # add to end
fruits.insert(1, "avocado")   # insert at index
fruits.remove("banana")       # remove by value
popped = fruits.pop()         # remove and return last item
fruits.pop(0)                 # remove and return item at index 0

# Other useful methods
len(fruits)              # number of items
fruits.sort()            # sort in place
sorted(fruits)           # returns new sorted list (original unchanged)
fruits.reverse()         # reverse in place
fruits.count("apple")   # how many times "apple" appears
fruits.index("cherry")  # index of first occurrence
"apple" in fruits        # True — membership test
```

**Gotcha:** `list2 = list1` does NOT copy the list — both names point to the same list. To copy: `list2 = list1.copy()` or `list2 = list1[:]`.

### Tuples

Like lists, but immutable — you can't change them after creation. Use tuples for data that shouldn't change (coordinates, RGB values, function return values).

```python
point = (3, 4)
rgb = (255, 128, 0)
single = (42,)   # note the trailing comma — required for single-item tuple

x, y = point    # unpacking
```

Because they're immutable, tuples are hashable and can be used as dictionary keys.

### Dictionaries

Key-value pairs. Keys must be immutable (strings, numbers, tuples). Values can be anything.

```python
person = {
    "name": "Alice",
    "age": 30,
    "city": "NYC"
}

# Access
person["name"]              # "Alice" — raises KeyError if missing
person.get("email")         # None — safe access, no KeyError
person.get("email", "N/A")  # "N/A" — default value

# Modify
person["age"] = 31          # update existing
person["email"] = "a@b.com" # add new key

# Delete
del person["city"]
popped = person.pop("email")  # remove and return value

# Iteration
person.keys()    # dict_keys(["name", "age"])
person.values()  # dict_values(["Alice", 31])
person.items()   # dict_items([("name", "Alice"), ("age", 31)])

for key, value in person.items():
    print(f"{key}: {value}")

"name" in person   # True — checks keys
```

### Sets

Unordered collections of unique elements. Great for deduplication and membership testing.

```python
colors = {"red", "green", "blue"}
also = set(["red", "red", "blue"])   # {"red", "blue"} — duplicates removed

# Modify
colors.add("yellow")
colors.remove("red")         # raises KeyError if not found
colors.discard("purple")     # safe — no error if not found

# Set operations
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}
a | b    # union: {1, 2, 3, 4, 5, 6}
a & b    # intersection: {3, 4}
a - b    # difference: {1, 2}
a ^ b    # symmetric difference: {1, 2, 5, 6}
```

**Gotcha:** `{}` creates an empty dict, NOT an empty set. Use `set()` for an empty set.

### When to Use Which

| Need | Use |
|------|-----|
| Ordered, changeable sequence | `list` |
| Fixed, ordered group (coordinates, records) | `tuple` |
| Named lookup by key | `dict` |
| Unique items, fast membership test | `set` |

## Example

```python
# collections.py — all four types in realistic use

# --- List: task manager ---
tasks = ["write tests", "fix bug", "deploy"]
tasks.append("write docs")
tasks.insert(0, "plan sprint")
print("Tasks:", tasks)
print("First task:", tasks[0])
print("Last task:", tasks[-1])

# --- Tuple: immutable records ---
employee = ("Alice", "Engineering", 95000)
name, dept, salary = employee    # unpack
print(f"\n{name} works in {dept} earning ${salary:,}")

# --- Dict: word frequency counter ---
text = "to be or not to be that is the question"
freq = {}
for word in text.split():
    freq[word] = freq.get(word, 0) + 1   # increment, defaulting to 0

print("\nWord frequencies:")
for word, count in sorted(freq.items(), key=lambda x: x[1], reverse=True):
    print(f"  '{word}': {count}")

# --- Set: find unique elements ---
all_tags = ["python", "web", "python", "api", "web", "testing", "python"]
unique_tags = set(all_tags)
print(f"\nAll tags: {all_tags}")
print(f"Unique tags: {unique_tags}")
print(f"Removed {len(all_tags) - len(unique_tags)} duplicates")

# Set intersection — common tags between two posts
post1_tags = {"python", "web", "api"}
post2_tags = {"python", "testing", "api"}
shared = post1_tags & post2_tags
print(f"Shared tags: {shared}")
```

## Exercise

**Build a simple student grade tracker.**

Create `grades.py` that:
1. Stores student data in a list of dicts — each dict has `"name"`, `"grades"` (a list of numbers), and `"id"` (a number)
   - Include at least 5 students with 4–6 grades each
2. For each student, calculate their average grade and add it to their dict as `"average"`
3. Find and print the student with the highest average
4. Use a set to find all unique grade values across all students
5. Print a summary: each student's name and average, sorted by average descending

Requirements:
- Must use at least one list, one dict, and one set
- Sorting must use Python's `sorted()` with a `key` argument
- Average should be rounded to 2 decimal places with `round()`

**Hint:** `sum(grades) / len(grades)` gives the average. To sort dicts by a field: `sorted(students, key=lambda s: s["average"], reverse=True)`.

## What's Next

You've completed Phase 1 — you know variables, control flow, functions, and collections. Phase 2 starts with string manipulation, diving deep into one of Python's most-used types.
