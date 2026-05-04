# 04: Object-Oriented Programming

## Overview

Object-oriented programming (OOP) lets you model real-world concepts as objects that bundle data (attributes) and behavior (methods) together. Python is a fully object-oriented language — even built-in types like strings and lists are objects. Understanding classes and OOP unlocks a powerful way to structure larger programs.

## Key Concepts

- A **class** is a blueprint; an **instance** (object) is a specific thing created from that blueprint
- `__init__` is the constructor — it runs when you create a new instance
- `self` refers to the instance itself and is the first parameter of every instance method
- **Inheritance** lets a class reuse and extend another class's behavior
- **Dunder methods** (e.g., `__str__`, `__repr__`, `__len__`) customize how objects behave with built-in operations

## Explanation

### Defining a Class

```python
class Dog:
    # class attribute — shared by all instances
    species = "Canis lupus familiaris"

    def __init__(self, name, breed, age):
        # instance attributes — unique per instance
        self.name = name
        self.breed = breed
        self.age = age

    def bark(self):
        return f"{self.name} says: Woof!"

    def describe(self):
        return f"{self.name} is a {self.age}-year-old {self.breed}"
```

### Creating Instances

```python
dog1 = Dog("Rex", "German Shepherd", 3)
dog2 = Dog("Bella", "Labrador", 5)

print(dog1.name)        # "Rex"
print(dog1.bark())      # "Rex says: Woof!"
print(Dog.species)      # class attribute via class
print(dog1.species)     # also accessible via instance
```

### Dunder Methods

Special methods with double underscores that Python calls in specific situations:

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        # Developer-facing string (used in REPL, debugging)
        return f"Vector({self.x}, {self.y})"

    def __str__(self):
        # User-facing string (used by print())
        return f"({self.x}, {self.y})"

    def __add__(self, other):
        # Enables: v1 + v2
        return Vector(self.x + other.x, self.y + other.y)

    def __len__(self):
        # Enables: len(v)
        return 2

    def __eq__(self, other):
        # Enables: v1 == v2
        return self.x == other.x and self.y == other.y

v1 = Vector(1, 2)
v2 = Vector(3, 4)
print(v1)           # (1, 2) — calls __str__
print(v1 + v2)      # (4, 6) — calls __add__
print(v1 == v2)     # False — calls __eq__
```

### Inheritance

A child class inherits all attributes and methods from the parent:

```python
class Animal:
    def __init__(self, name, sound):
        self.name = name
        self.sound = sound

    def speak(self):
        return f"{self.name} says {self.sound}"

    def __repr__(self):
        return f"{type(self).__name__}({self.name!r})"


class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name, "Woof")  # call parent __init__
        self.breed = breed

    def fetch(self, item):
        return f"{self.name} fetches the {item}!"


class Cat(Animal):
    def __init__(self, name):
        super().__init__(name, "Meow")

    def purr(self):
        return f"{self.name} purrs..."


dog = Dog("Rex", "Husky")
cat = Cat("Whiskers")

print(dog.speak())    # inherited from Animal
print(dog.fetch("ball"))   # Dog-specific
print(cat.purr())     # Cat-specific

# isinstance checks
print(isinstance(dog, Dog))     # True
print(isinstance(dog, Animal))  # True — Dog IS-A Animal
print(isinstance(dog, Cat))     # False
```

### @property

The `@property` decorator lets you define getter/setter methods that look like attribute access:

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius   # underscore = "private" convention

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero!")
        self._celsius = value

    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32

t = Temperature(100)
print(t.fahrenheit)    # 212.0 — no parentheses, reads like an attribute
t.celsius = 0
print(t.fahrenheit)    # 32.0
```

### Class Methods and Static Methods

```python
class Circle:
    PI = 3.14159

    def __init__(self, radius):
        self.radius = radius

    def area(self):
        # instance method — has access to self
        return self.PI * self.radius ** 2

    @classmethod
    def from_diameter(cls, diameter):
        # class method — receives the class, not an instance
        # useful as an alternative constructor
        return cls(diameter / 2)

    @staticmethod
    def is_valid_radius(r):
        # static method — no access to self or cls
        # just a utility function that logically belongs here
        return r > 0

c1 = Circle(5)
c2 = Circle.from_diameter(10)   # alternative constructor
print(c1.area())                # 78.53975
print(Circle.is_valid_radius(-1))  # False
```

## Example

```python
# oop.py — a small library system

class Book:
    def __init__(self, title, author, isbn, pages):
        self.title = title
        self.author = author
        self.isbn = isbn
        self.pages = pages
        self._checked_out = False

    @property
    def available(self):
        return not self._checked_out

    def checkout(self):
        if self._checked_out:
            raise RuntimeError(f"'{self.title}' is already checked out")
        self._checked_out = True
        return self

    def return_book(self):
        self._checked_out = False
        return self

    def __repr__(self):
        status = "available" if self.available else "checked out"
        return f"Book({self.title!r}, {self.author!r}, {status})"

    def __str__(self):
        return f'"{self.title}" by {self.author}'


class Library:
    def __init__(self, name):
        self.name = name
        self._books = []

    def add_book(self, book):
        self._books.append(book)
        return self

    def find_by_author(self, author):
        return [b for b in self._books if author.lower() in b.author.lower()]

    def find_available(self):
        return [b for b in self._books if b.available]

    def __len__(self):
        return len(self._books)

    def __repr__(self):
        return f"Library({self.name!r}, {len(self)} books)"


# --- Using the library ---
lib = Library("City Library")

books = [
    Book("Clean Code", "Robert Martin", "9780132350884", 431),
    Book("The Pragmatic Programmer", "David Thomas", "9780201616224", 352),
    Book("Python Cookbook", "David Beazley", "9781449340377", 706),
    Book("Fluent Python", "Luciano Ramalho", "9781491946008", 792),
]

for book in books:
    lib.add_book(book)

print(lib)
print(f"Total books: {len(lib)}")

# Checkout a book
books[0].checkout()
print(f"\nAfter checkout:")
print(f"  Available: {len(lib.find_available())} books")

for book in lib.find_available():
    print(f"  - {book}")
```

## Exercise

**Build a bank account system.**

Create `bank.py` with these classes:

1. `BankAccount`:
   - `__init__(self, owner, balance=0.0)` — owner name and starting balance
   - `deposit(amount)` — adds to balance, raises `ValueError` if amount <= 0
   - `withdraw(amount)` — subtracts from balance, raises `ValueError` if insufficient funds or amount <= 0
   - `balance` property — returns current balance (read-only from outside)
   - `__str__` — e.g., `"Alice's account: $1,234.56"`
   - `transaction_history` — list of strings describing each deposit/withdrawal

2. `SavingsAccount(BankAccount)`:
   - Inherits from `BankAccount`
   - Adds `interest_rate` attribute (e.g., 0.05 for 5%)
   - `add_interest()` method — adds `balance * interest_rate` to balance

Write a main block that creates accounts, makes transactions, adds interest, and prints the transaction history.

**Hint:** Use `f"${amount:,.2f}"` to format money with commas and 2 decimal places.

## What's Next

With OOP in your toolkit, the next topic covers error handling — how to anticipate, catch, and handle errors gracefully to build robust programs.
