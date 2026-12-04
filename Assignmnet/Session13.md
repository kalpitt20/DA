### Task 1: Recursive Sum of Monthly Dues

**Code:**

```python
def sum_dues(dues_list):
    if not dues_list:
        return 0
    return dues_list[0] + sum_dues(dues_list[1:])

monthly_dues = [2500, 2500, 2500, 2750, 2750, 2750, 2750, 3000, 3000, 3000, 3000, 3200]

recursive_total = sum_dues(monthly_dues)
builtin_total = sum(monthly_dues)

print(f"Recursive sum_dues() result: {recursive_total}")
print(f"Built-in sum() result:      {builtin_total}")
```

**Output:**

```text
Recursive sum_dues() result: 33700
Built-in sum() result:      33700
```

### Task 2: Recursive Total of Nested Block Dues

**Code:**

```python
def total_nested(block):
    total = 0
    for item in block:
        if type(item) is list:
            total += total_nested(item)
        else:
            total += item
    return total

wing_a = [
    [2500, 2500, 2800, 2800],  # Floor 1 (4 flats)
    [2600, 2600, 2900, 2900],  # Floor 2 (4 flats)
    [2700, 2700, 3000, 3000]   # Floor 3 (4 flats)
]

grand_total = total_nested(wing_a)
flat_sum = sum(due for floor in wing_a for due in floor)

print(f"Nested Grand Total: {grand_total}")
print(f"Matches sum of all 12 values: {grand_total == flat_sum}")
```

**Output:**

```text
Nested Grand Total: 33000
Matches sum of all 12 values: True
```

### Task 3: Recursive Late Fee Growth with Depth Indentation

**Code:**

```python
def late_fee_amount(amount, months, depth=0):
    indent = "  " * depth
    print(f"{indent}Depth {depth} | Months left: {months} | Current amount: Rs {amount:.2f}")
    if months == 0:
        return amount
    return late_fee_amount(amount * 1.02, months - 1, depth + 1)

recursive_fee = late_fee_amount(2000, 4)

# For loop comparison
loop_fee = 2000
for _ in range(4):
    loop_fee *= 1.02

print(f"\nRecursive final amount: Rs {recursive_fee:.2f}")
print(f"For-loop final amount:  Rs {loop_fee:.2f}")
```

**Output:**

```text
Depth 0 | Months left: 4 | Current amount: Rs 2000.00
  Depth 1 | Months left: 3 | Current amount: Rs 2040.00
    Depth 2 | Months left: 2 | Current amount: Rs 2080.80
      Depth 3 | Months left: 1 | Current amount: Rs 2122.42
        Depth 4 | Months left: 0 | Current amount: Rs 2164.86

Recursive final amount: Rs 2164.86
For-loop final amount:  Rs 2164.86
```

### Task 4: Global vs. Local Variable Scope

**Code:**

```python
maintenance_total = 0

def add_due(amount):
    global maintenance_total
    maintenance_total += amount
    print(f"Inside add_due(): updated global maintenance_total to {maintenance_total}")

def local_due_demo(amount):
    # maintenance_total += amount  # Raises UnboundLocalError: cannot access local variable 'maintenance_total' where it is not associated with a value
    maintenance_total = amount
    print(f"Inside local_due_demo(): local maintenance_total is {maintenance_total}")

print(f"Initial global maintenance_total: {maintenance_total}")
add_due(2500)
print(f"Global after add_due(): {maintenance_total}\n")

local_due_demo(5000)
print(f"Global after local_due_demo(): {maintenance_total}")
```

**Output:**

```text
Initial global maintenance_total: 0
Inside add_due(): updated global maintenance_total to 2500
Global after add_due(): 2500

Inside local_due_demo(): local maintenance_total is 5000
Global after local_due_demo(): 2500
```