### Task 1: Map & Lambda for Percentages

**Code:**

```python
students = [
    {"name": "aarav sharma", "marks": 135},
    {"name": "priya patel", "marks": 148},
    {"name": "rohan verma", "marks": 96},
    {"name": "sneha iyer", "marks": 122},
    {"name": "vikram singh", "marks": 72},
    {"name": "ananya das", "marks": 118},
    {"name": "kabir joshi", "marks": 141},
    {"name": "meera nair", "marks": 105},
    {"name": "arjun reddy", "marks": 88},
    {"name": "diya menon", "marks": 129}
]

percentages = list(map(lambda s: round((s['marks'] / 150) * 100, 1), students))
print("Percentages:", percentages)
```

**Output:**

```text
Percentages: [90.0, 98.7, 64.0, 81.3, 48.0, 78.7, 94.0, 70.0, 58.7, 86.0]
```

### Task 2: Filter & Sort Students

**Code:**

```python
above_75 = list(filter(lambda s: (s['marks'] / 150) * 100 > 75, students))
above_75_names = [s['name'] for s in above_75]

print(f"Count of students above 75%: {len(above_75)}")
print(f"Names: {above_75_names}")

top_3 = sorted(students, key=lambda s: s['marks'], reverse=True)[:3]
print("\nTop 3 Students by Marks:")
for s in top_3:
    print(f"{s['name']} - {s['marks']}/150")
```

**Output:**

```text
Count of students above 75%: 6
Names: ['aarav sharma', 'priya patel', 'sneha iyer', 'ananya das', 'kabir joshi', 'diya menon']

Top 3 Students by Marks:
priya patel - 148/150
kabir joshi - 141/150
aarav sharma - 135/150
```

### Task 3: Reduce for Fee Payments

**Code:**

```python
from functools import reduce

fee_payments = [9000, 8100, 15300, 4275, 9000, 12500, 8100, 9000, 14000, 6500]

total_fees = reduce(lambda acc, fee: acc + fee, fee_payments)
highest_payment = reduce(lambda a, b: a if a > b else b, fee_payments)

print(f"Total Fees Collected: {total_fees}")
print(f"Highest Single Payment: {highest_payment}")
```

**Output:**

```text
Total Fees Collected: 95775
Highest Single Payment: 15300
```

### Task 4: Custom Higher-Order Function `apply_to_all`

**Code:**

```python
def assign_grade(percentage):
    if percentage >= 90:
        return 'A+'
    elif percentage >= 80:
        return 'A'
    elif percentage >= 70:
        return 'B'
    elif percentage >= 60:
        return 'C'
    elif percentage >= 50:
        return 'D'
    else:
        return 'F'

def apply_to_all(func, items):
    return [func(item) for item in items]

title_names = apply_to_all(lambda s: s['name'].title(), students)
grace_marks = apply_to_all(lambda s: min(s['marks'] + 5, 150), students)
grades = apply_to_all(lambda pct: assign_grade(pct), percentages)

print("Names in Title Case:", title_names)
print("Marks with Grace (Capped at 150):", grace_marks)
print("Assigned Grades:", grades)
```

**Output:**

```text
Names in Title Case: ['Aarav Sharma', 'Priya Patel', 'Rohan Verma', 'Sneha Iyer', 'Vikram Singh', 'Ananya Das', 'Kabir Joshi', 'Meera Nair', 'Arjun Reddy', 'Diya Menon']
Marks with Grace (Capped at 150): [140, 150, 101, 127, 77, 123, 146, 110, 93, 134]
Assigned Grades: ['A+', 'A+', 'C', 'A', 'F', 'B', 'A+', 'B', 'D', 'A']
```