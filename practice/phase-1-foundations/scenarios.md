# Practice Scenarios: Python — Phase 1 (Foundations)

---

## Scenario 1: Ticket Price Calculator

**Context:** You're building the checkout logic for an online event ticketing system. Ticket prices vary based on the attendee's age category, and there are bulk discounts for groups.

**Your Task:**
Write a script that calculates the total ticket price for a group purchase.

**Requirements:**
- Define a function `ticket_price(age)` that returns the base price:
  - Under 5: free ($0)
  - 5–17: $12
  - 18–64: $25
  - 65 and over: $15
- Define a function `group_discount(count)` that returns a discount multiplier:
  - Fewer than 5 tickets: no discount (1.0)
  - 5–9 tickets: 10% off (0.9)
  - 10 or more: 20% off (0.8)
- Define a function `total_cost(ages)` that accepts a list of ages, calculates per-ticket prices, applies the group discount, and returns the total
- Print a breakdown showing each ticket price, the discount applied, and the final total

**Hint:** Calculate all individual prices first, then apply the multiplier to the sum.

## Solution

```python
def ticket_price(age):
    """Return the base ticket price for a given age."""
    if age < 5:
        return 0
    elif age <= 17:
        return 12
    elif age <= 64:
        return 25
    else:
        return 15


def group_discount(count):
    """Return the discount multiplier based on group size."""
    if count >= 10:
        return 0.8
    elif count >= 5:
        return 0.9
    else:
        return 1.0


def total_cost(ages):
    """Calculate total ticket cost for a group of attendees."""
    prices = [ticket_price(age) for age in ages]
    multiplier = group_discount(len(ages))
    subtotal = sum(prices)
    total = subtotal * multiplier

    print("--- Ticket Breakdown ---")
    for i, (age, price) in enumerate(zip(ages, prices), 1):
        print(f"  Ticket {i}: age {age} -> ${price}")
    print(f"Subtotal: ${subtotal}")
    print(f"Discount: {int((1 - multiplier) * 100)}% off")
    print(f"Total: ${total:.2f}")
    return total


# Test with a group of 6
attendees = [34, 8, 67, 2, 19, 45]
total_cost(attendees)
```

Expected output:
```
--- Ticket Breakdown ---
  Ticket 1: age 34 -> $25
  Ticket 2: age 8 -> $12
  Ticket 3: age 67 -> $15
  Ticket 4: age 2 -> $0
  Ticket 5: age 19 -> $25
  Ticket 6: age 45 -> $25
Subtotal: $102
Discount: 10% off
Total: $91.80
```

---

## Scenario 2: Student Grade Report

**Context:** A teacher has recorded scores for several students across multiple tests. You need to generate a grade report that shows each student's average, letter grade, and class statistics.

**Your Task:**
Build a grade reporting system using dictionaries and lists.

**Requirements:**
- Store students as a list of dicts: `{"name": str, "scores": list[int]}`
- Include at least 5 students with 3–5 scores each
- For each student, compute their average (rounded to 1 decimal place)
- Assign a letter grade: A (90+), B (80–89), C (70–79), D (60–69), F (below 60)
- Print a formatted report showing name, average, and grade
- Print the class average and the name of the top student
- Collect all scores into a set to find unique score values

**Hint:** To find the top student, use `max()` with a `key` argument on your students list.

## Solution

```python
students = [
    {"name": "Alice", "scores": [92, 88, 95, 91]},
    {"name": "Bob", "scores": [74, 68, 71, 80]},
    {"name": "Carol", "scores": [85, 90, 88, 92]},
    {"name": "David", "scores": [55, 62, 58]},
    {"name": "Eve", "scores": [98, 100, 97, 95]},
]


def letter_grade(average):
    if average >= 90:
        return "A"
    elif average >= 80:
        return "B"
    elif average >= 70:
        return "C"
    elif average >= 60:
        return "D"
    else:
        return "F"


# Compute averages and add to each student dict
for student in students:
    avg = sum(student["scores"]) / len(student["scores"])
    student["average"] = round(avg, 1)
    student["grade"] = letter_grade(avg)

# Print report
print(f"{'Name':<10} {'Average':>8} {'Grade':>6}")
print("-" * 27)
for s in sorted(students, key=lambda s: s["average"], reverse=True):
    print(f"{s['name']:<10} {s['average']:>8.1f} {s['grade']:>6}")

# Class statistics
all_avgs = [s["average"] for s in students]
class_avg = sum(all_avgs) / len(all_avgs)
top_student = max(students, key=lambda s: s["average"])

print(f"\nClass average: {class_avg:.1f}")
print(f"Top student: {top_student['name']} ({top_student['average']})")

# Unique scores
all_scores = {score for s in students for score in s["scores"]}
print(f"Unique scores recorded: {len(all_scores)}")
```

---

## Scenario 3: ATM Withdrawal Simulator

**Context:** You're implementing the withdrawal logic for an ATM. The machine only dispenses $20 and $50 bills, has a daily withdrawal limit, and must validate inputs.

**Your Task:**
Write a script that simulates an ATM withdrawal session.

**Requirements:**
- Starting balance: $1,000
- Daily withdrawal limit: $500
- ATM only has $20 and $50 bills (prefer $50 bills, use $20s for the remainder)
- Use a `while` loop to keep accepting withdrawal requests until the user enters 0
- Validate: amount must be > 0, divisible by 20, not exceed balance, not exceed remaining daily limit
- For valid withdrawals, print the bill breakdown and updated balance
- Track total withdrawn today and enforce the daily limit

**Hint:** `amount % 50` gives the remainder after using as many $50 bills as possible.

## Solution

```python
balance = 1000.0
daily_limit = 500
withdrawn_today = 0

print("=== ATM Withdrawal System ===")
print(f"Balance: ${balance:.2f} | Daily limit remaining: ${daily_limit - withdrawn_today}")

while True:
    try:
        amount = int(input("\nEnter withdrawal amount (0 to exit): $"))
    except ValueError:
        print("Please enter a whole number.")
        continue

    if amount == 0:
        print(f"\nSession ended. Total withdrawn today: ${withdrawn_today}")
        print(f"Remaining balance: ${balance:.2f}")
        break

    # Validations
    if amount < 0:
        print("Amount must be positive.")
        continue
    if amount % 20 != 0:
        print("Amount must be divisible by $20.")
        continue
    if amount > balance:
        print(f"Insufficient funds. Balance: ${balance:.2f}")
        continue
    remaining_limit = daily_limit - withdrawn_today
    if amount > remaining_limit:
        print(f"Exceeds daily limit. You can still withdraw ${remaining_limit}.")
        continue

    # Dispense bills — prefer $50s
    fifties = amount // 50
    remainder = amount % 50
    twenties = remainder // 20

    balance -= amount
    withdrawn_today += amount

    print(f"Dispensing: {fifties} x $50 + {twenties} x $20")
    print(f"New balance: ${balance:.2f} | Daily remaining: ${daily_limit - withdrawn_today}")
```

---

## Scenario 4: Word Frequency Counter

**Context:** You're building a simple analytics tool that processes user-submitted text and reports the most common words.

**Your Task:**
Write a function that analyzes text and returns word frequency statistics.

**Requirements:**
- Define `analyze_text(text)` that returns a dict with:
  - `"word_count"`: total number of words
  - `"unique_words"`: count of distinct words (case-insensitive)
  - `"top_5"`: list of the 5 most common words as `(word, count)` tuples
  - `"longest_word"`: the longest word in the text
- Ignore punctuation: strip `.`, `,`, `!`, `?`, `"`, `'` from each word
- Case-insensitive (treat "Python" and "python" as the same)
- Print the results in a readable format
- Test with at least two different inputs

**Hint:** Build a frequency dict using a `for` loop and `dict.get(word, 0) + 1`.

## Solution

```python
def analyze_text(text):
    """Analyze a block of text and return frequency statistics."""
    # Clean and split
    raw_words = text.split()
    words = [w.strip(".,!?\"'").lower() for w in raw_words if w.strip(".,!?\"'")]

    # Build frequency dict
    freq = {}
    for word in words:
        freq[word] = freq.get(word, 0) + 1

    # Top 5: sort by count descending, then alphabetically for ties
    sorted_words = sorted(freq.items(), key=lambda x: (-x[1], x[0]))
    top_5 = sorted_words[:5]

    longest = max(words, key=len) if words else ""

    return {
        "word_count": len(words),
        "unique_words": len(freq),
        "top_5": top_5,
        "longest_word": longest,
    }


def print_analysis(text, label=""):
    print(f"\n=== Analysis: {label} ===")
    result = analyze_text(text)
    print(f"Total words:   {result['word_count']}")
    print(f"Unique words:  {result['unique_words']}")
    print(f"Longest word:  '{result['longest_word']}'")
    print("Top 5 words:")
    for word, count in result["top_5"]:
        bar = "#" * count
        print(f"  {word:<15} {bar} ({count})")


text1 = "Python is great. Python is easy. Python is fun and Python is everywhere!"
text2 = "To be or not to be, that is the question. Whether tis nobler in the mind to suffer."

print_analysis(text1, "Python hype")
print_analysis(text2, "Shakespeare")
```

---

## Scenario 5: Simple Budget Tracker

**Context:** You're building a personal budget tracker that categorizes expenses and checks whether spending is within budget limits.

**Your Task:**
Track expenses across categories using a dictionary, loop over a list of transactions, and report on budget status.

**Requirements:**
- Define budget limits per category: `{"food": 400, "transport": 150, "entertainment": 100, "utilities": 200}`
- Process a list of expense tuples: `(category, amount, description)`
- Use a dict to accumulate total spending per category
- After processing, print each category showing: spent, limit, and status (OK / OVER BUDGET)
- Print total spent and flag any over-budget categories
- Use `continue` to skip any expense with an unknown category (print a warning)

**Hint:** Check `if category not in budgets` and use `continue` to skip unknowns.

## Solution

```python
budgets = {
    "food": 400,
    "transport": 150,
    "entertainment": 100,
    "utilities": 200,
}

expenses = [
    ("food", 45.50, "Groceries"),
    ("transport", 30.00, "Metro card top-up"),
    ("entertainment", 60.00, "Cinema tickets"),
    ("food", 120.00, "Restaurant dinner"),
    ("utilities", 85.00, "Electricity bill"),
    ("gym", 40.00, "Monthly membership"),   # unknown category
    ("food", 200.00, "Weekly groceries"),
    ("transport", 90.00, "Uber rides"),
    ("entertainment", 55.00, "Concert ticket"),
    ("utilities", 130.00, "Internet bill"),
]

# Accumulate spending
spending = {category: 0.0 for category in budgets}

print("Processing expenses:")
for category, amount, description in expenses:
    if category not in budgets:
        print(f"  [WARNING] Unknown category '{category}': {description} (${amount:.2f}) — skipped")
        continue
    spending[category] += amount
    print(f"  {category}: ${amount:.2f} ({description})")

# Report
print("\n=== Budget Report ===")
print(f"{'Category':<15} {'Spent':>8} {'Limit':>8} {'Status'}")
print("-" * 42)

over_budget = []
for category in budgets:
    spent = spending[category]
    limit = budgets[category]
    status = "OK" if spent <= limit else "OVER BUDGET"
    if spent > limit:
        over_budget.append(category)
    print(f"{category:<15} ${spent:>7.2f} ${limit:>7} {status}")

total = sum(spending.values())
print(f"\nTotal spent: ${total:.2f}")

if over_budget:
    print(f"Over budget in: {', '.join(over_budget)}")
else:
    print("All categories within budget!")
```
