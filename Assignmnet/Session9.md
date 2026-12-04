### Task 1: Calculate Percentage

**Code:**
```python
def calculate_percentage(marks_obtained, max_marks):
    percentage = (marks_obtained / max_marks) * 100
    return round(percentage, 2)

# Calling for 3 students
student1_pct = calculate_percentage(435, 500)
student2_pct = calculate_percentage(389, 500)
student3_pct = calculate_percentage(492, 500)

print(f"Student 1 Percentage: {student1_pct}%")
print(f"Student 2 Percentage: {student2_pct}%")
print(f"Student 3 Percentage: {student3_pct}%")
```

**Output:**
```text
Student 1 Percentage: 87.0%
Student 2 Percentage: 77.8%
Student 3 Percentage: 98.4%
```

---

### Task 2: Assign Grade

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

# Testing on 6 values including boundaries 90, 80, and 49.99
test_percentages = [95.5, 90, 80, 68.4, 52.0, 49.99]

for pct in test_percentages:
    print(f"Percentage: {pct}% -> Grade: {assign_grade(pct)}")
```

**Output:**
```text
Percentage: 95.5% -> Grade: A+
Percentage: 90% -> Grade: A+
Percentage: 80% -> Grade: A
Percentage: 68.4% -> Grade: C
Percentage: 52.0% -> Grade: D
Percentage: 49.99% -> Grade: F
```

---

### Task 3: Calculate Fee

**Code:**
```python
def calculate_fee(base_fee, months=6, discount_pct=0):
    gross_fee = base_fee * months
    discount_amount = gross_fee * (discount_pct / 100)
    total_fee = gross_fee - discount_amount
    return round(total_fee, 2)

# 1. Positional arguments
fee_positional = calculate_fee(1500, 12, 15)

# 2. Keyword arguments
fee_keyword = calculate_fee(base_fee=1500, months=3, discount_pct=5)

# 3. Only base_fee (uses defaults: months=6, discount_pct=0)
fee_default = calculate_fee(1500)

# 4. With a 10 percent discount (uses default months=6)
fee_discount = calculate_fee(1500, discount_pct=10)

print(f"Positional Arguments Total: {fee_positional}")
print(f"Keyword Arguments Total: {fee_keyword}")
print(f"Only base_fee Total: {fee_default}")
print(f"10% Discount Total: {fee_discount}")
```

**Output:**
```text
Positional Arguments Total: 15300.0
Keyword Arguments Total: 4275.0
Only base_fee Total: 9000.0
10% Discount Total: 8100.0
```

---

### Task 4: Build Report Line & Class Average

**Code:**
```python
def build_report_line(name, marks, max_marks=100):
    pct = calculate_percentage(marks, max_marks)
    grade = assign_grade(pct)
    return f"{name} | {pct}% | {grade}"

students = [
    ("Aarav", 78),
    ("Priya", 92),
    ("Rohan", 64),
    ("Sneha", 85),
    ("Vikram", 48),
    ("Ananya", 81)
]

total_percentage = 0

for name, marks in students:
    print(build_report_line(name, marks))
    total_percentage += calculate_percentage(marks, 100)

class_average = round(total_percentage / len(students), 2)
print(f"\nClass Average Percentage: {class_average}%")
```

**Output:**
```text
Aarav | 78.0% | B
Priya | 92.0% | A+
Rohan | 64.0% | C
Sneha | 85.0% | A
Vikram | 48.0% | F
Ananya | 81.0% | A

Class Average Percentage: 74.67%
```