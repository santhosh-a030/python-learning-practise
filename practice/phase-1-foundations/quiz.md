# Quiz: Python — Phase 1 (Foundations)

---

## Q1: What is the difference between `=` and `==` in Python?

`=` is the **assignment operator** — it binds a name to a value: `x = 10` makes `x` refer to the integer `10`.

`==` is the **equality comparison operator** — it tests whether two values are equal and returns `True` or `False`: `x == 10` asks "does x equal 10?"

Mixing them up is a common beginner mistake. `if x = 10:` is a syntax error in Python (unlike some other languages).

---

## Q2: What will this print, and why?

```python
x = 5
y = 2

print(x / y)
print(x // y)
print(x % y)
```

- `x / y` → `2.5` — regular division always returns a `float` in Python 3, even if the result is whole
- `x // y` → `2` — floor division truncates toward negative infinity, returning an `int` when both operands are `int`
- `x % y` → `1` — modulo returns the remainder (5 = 2×2 + **1**)

This is a Python 3 change: in Python 2, `5 / 2` would return `2`. This is why Python 2 is dangerous for math-heavy code.

---

## Q3: What values are "falsy" in Python?

The following values all evaluate to `False` in a boolean context:
- `0` (integer zero)
- `0.0` (float zero)
- `""` (empty string)
- `[]` (empty list)
- `{}` (empty dict)
- `set()` (empty set)
- `()` (empty tuple)
- `None`
- `False`

Everything else is truthy. This matters because `if my_list:` is idiomatic Python for "if the list is non-empty" — you don't need `if len(my_list) > 0:`.

---

## Q4: What is the difference between `is` and `==`?

`==` checks **value equality**: do the two objects have the same value?
`is` checks **identity**: are the two names pointing to the *exact same object in memory*?

```python
a = [1, 2, 3]
b = [1, 2, 3]

a == b   # True  — same values
a is b   # False — different objects
```

Always use `is` when checking for `None` (`if x is None:`), never `==`. Python guarantees `None` is a singleton, so `is` is both correct and slightly faster.

Never use `is` to compare integers, strings, or other values — Python caches some small integers and interned strings, which can make `is` return `True` coincidentally, but this is an implementation detail you cannot rely on.

---

## Q5: What happens when you run this code?

```python
def add_item(item, items=[]):
    items.append(item)
    return items

print(add_item("a"))
print(add_item("b"))
print(add_item("c"))
```

This is the **mutable default argument trap**. The output is:
```
['a']
['a', 'b']
['a', 'b', 'c']
```

The default `[]` is created **once** when the function is defined, not each time it's called. Every call that doesn't provide `items` shares the same list object, so items accumulate across calls.

The fix:
```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items
```

---

## Q6: What is the scope of a variable defined inside a function?

Variables created inside a function are **local** to that function. They don't exist in the enclosing or global scope, and they're destroyed when the function returns.

```python
def my_func():
    x = 10

my_func()
print(x)   # NameError: name 'x' is not defined
```

A function can *read* variables from outer scopes (enclosing and global), but to *modify* a global variable, you must declare it with `global`:

```python
count = 0

def increment():
    global count
    count += 1
```

In practice, using `global` is a code smell — prefer returning values from functions instead of modifying globals.

---

## Q7: What is the difference between a list and a tuple?

Both are ordered sequences that can hold any type of value. The key difference:

- **List** (`[1, 2, 3]`): mutable — you can add, remove, or change items after creation
- **Tuple** (`(1, 2, 3)`): immutable — once created, it cannot be changed

Because tuples are immutable, they are:
- **Hashable** (can be used as dict keys or set elements)
- Slightly faster and more memory-efficient
- Semantically signal "this data shouldn't change"

Use tuples for fixed records (e.g., `(latitude, longitude)`, RGB values, function return values). Use lists when you need to build up or modify a collection.

A one-item tuple requires a trailing comma: `(42,)` — without it, `(42)` is just the integer 42 in parentheses.

---

## Q8: What will `{}` create — a dict or a set?

An empty `{}` creates an **empty dict**, not a set.

```python
type({})      # <class 'dict'>
type({1, 2})  # <class 'set'>  — non-empty {} with no colons is a set
type(set())   # <class 'set'>  — this is always a set
```

To create an empty set: `set()`. This is a subtle gotcha that trips up people familiar with mathematical set notation.

---

## Q9: What does `range(2, 10, 2)` produce?

`range(start, stop, step)` generates integers starting at `start`, up to but not including `stop`, incrementing by `step`.

`range(2, 10, 2)` produces: `2, 4, 6, 8`

- Starts at 2
- Stops before 10
- Steps by 2

`range(n)` is shorthand for `range(0, n, 1)`. The stop value is **exclusive**, which is consistent with list indexing and slicing in Python.

---

## Q10: What is the difference between `break` and `continue`?

Both affect loop execution, but differently:

- **`break`**: immediately exits the entire loop. Execution resumes after the loop block.
- **`continue`**: skips the rest of the current iteration and jumps to the next one. The loop itself keeps running.

```python
for i in range(10):
    if i == 5:
        break       # exits when i is 5 — prints 0,1,2,3,4
    print(i)

for i in range(10):
    if i % 2 == 0:
        continue    # skips even numbers — prints 1,3,5,7,9
    print(i)
```

---

## Q11: What does `*args` collect, and what type is it inside the function?

`*args` in a function definition collects all extra **positional arguments** that aren't matched by regular parameters. Inside the function, `args` is a **tuple**.

```python
def total(*args):
    print(type(args))   # <class 'tuple'>
    return sum(args)

total(1, 2, 3, 4)   # args = (1, 2, 3, 4)
```

Similarly, `**kwargs` collects extra keyword arguments as a **dict**.

The names `args` and `kwargs` are just conventions — `*numbers` and `**options` are equally valid. The `*` and `**` are what matter.

---

## Q12: What is the difference between `.sort()` and `sorted()`?

- **`.sort()`**: mutates the list in place, returns `None`
- **`sorted()`**: returns a new sorted list, the original is unchanged

```python
nums = [3, 1, 4, 1, 5]

sorted_nums = sorted(nums)  # [1, 1, 3, 4, 5] — new list
print(nums)                  # [3, 1, 4, 1, 5] — unchanged

result = nums.sort()         # None — .sort() returns None!
print(nums)                  # [1, 1, 3, 4, 5] — mutated in place
```

A common mistake is `nums = nums.sort()` which sets `nums` to `None`. Use `sorted()` when you need to keep the original, or `list.sort()` when in-place is fine. Both accept `key=` and `reverse=True`.
