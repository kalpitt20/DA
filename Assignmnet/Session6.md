# Task 1

```python
menu_prices = {
    "Veg Thali": 120,
    "Dal Khichdi": 90,
    "Gujarati Kadhi Rice": 100,
    "Paneer Roll": 80,
    "Undhiyu Combo": 150,
    "Mini Meal": 70,
}
print(menu_prices)

menu_prices["Thepla Combo"] = 85
print(menu_prices)

menu_prices["Sev Tameta Meal"] = 110
print(menu_prices)

menu_prices["Veg Thali"] = round(menu_prices["Veg Thali"] * 1.10)
print(menu_prices)

menu_prices["Undhiyu Combo"] = round(menu_prices["Undhiyu Combo"] * 1.10)
print(menu_prices)

removed_price = menu_prices.pop("Mini Meal")
print("Removed Mini Meal:", removed_price)
print(menu_prices)
```

```
{'Veg Thali': 120, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 150, 'Mini Meal': 70}
{'Veg Thali': 120, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 150, 'Mini Meal': 70, 'Thepla Combo': 85}
{'Veg Thali': 120, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 150, 'Mini Meal': 70, 'Thepla Combo': 85, 'Sev Tameta Meal': 110}
{'Veg Thali': 132, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 150, 'Mini Meal': 70, 'Thepla Combo': 85, 'Sev Tameta Meal': 110}
{'Veg Thali': 132, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 165, 'Mini Meal': 70, 'Thepla Combo': 85, 'Sev Tameta Meal': 110}
Removed Mini Meal: 70
{'Veg Thali': 132, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 165, 'Thepla Combo': 85, 'Sev Tameta Meal': 110}
```

# Task 2

```python
customers = {
    "C101": {"name": "Riya Shah", "area": "Satellite", "plan": "Monthly"},
    "C102": {"name": "Amit Patel", "area": "Vastrapur", "plan": "Weekly"},
    "C103": {"name": "Neha Joshi", "area": "Bopal", "plan": "Monthly"},
    "C104": {"name": "Karan Mehta", "area": "Satellite", "plan": "Daily"},
    "C105": {"name": "Pooja Desai", "area": "Bopal", "plan": "Weekly"},
}

print("C102 area:", customers["C102"]["area"])
print("C103 diet note:", customers["C103"].get("diet_note", "none"))
print(list(customers.keys()))
print(len(customers))
```

```
C102 area: Vastrapur
C103 diet note: none
['C101', 'C102', 'C103', 'C104', 'C105']
5
```

# Task 3

```python
monday_customers = {"C101", "C102", "C103", "C104", "C105", "C106", "C107", "C108"}
tuesday_customers = {"C103", "C104", "C105", "C109", "C110", "C111", "C112", "C113"}

all_customers = monday_customers | tuesday_customers
repeat_customers = monday_customers & tuesday_customers
new_tuesday = tuesday_customers - monday_customers

print("Union:", sorted(all_customers), len(all_customers))
print("Intersection:", sorted(repeat_customers), len(repeat_customers))
print("Tuesday only:", sorted(new_tuesday), len(new_tuesday))
```

```
Union: ['C101', 'C102', 'C103', 'C104', 'C105', 'C106', 'C107', 'C108', 'C109', 'C110', 'C111', 'C112', 'C113'] 13
Intersection: ['C103', 'C104', 'C105'] 3
Tuesday only: ['C109', 'C110', 'C111', 'C112', 'C113'] 5
```

# Task 4

```python
daily_summary = {
    "monday_count": len(monday_customers),
    "tuesday_count": len(tuesday_customers),
    "repeat_customers": len(repeat_customers),
    "repeat_rate_pct": round(len(repeat_customers) / len(monday_customers) * 100, 1),
    "new_tuesday": len(new_tuesday),
}

for key, value in daily_summary.items():
    print(key, ":", value)
```

```
monday_count : 8
tuesday_count : 8
repeat_customers : 3
repeat_rate_pct : 37.5
new_tuesday : 5
```

# Restart & Run All

```
{'Veg Thali': 120, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 150, 'Mini Meal': 70}
{'Veg Thali': 120, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 150, 'Mini Meal': 70, 'Thepla Combo': 85}
{'Veg Thali': 120, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 150, 'Mini Meal': 70, 'Thepla Combo': 85, 'Sev Tameta Meal': 110}
{'Veg Thali': 132, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 150, 'Mini Meal': 70, 'Thepla Combo': 85, 'Sev Tameta Meal': 110}
{'Veg Thali': 132, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 165, 'Mini Meal': 70, 'Thepla Combo': 85, 'Sev Tameta Meal': 110}
Removed Mini Meal: 70
{'Veg Thali': 132, 'Dal Khichdi': 90, 'Gujarati Kadhi Rice': 100, 'Paneer Roll': 80, 'Undhiyu Combo': 165, 'Thepla Combo': 85, 'Sev Tameta Meal': 110}
C102 area: Vastrapur
C103 diet note: none
['C101', 'C102', 'C103', 'C104', 'C105']
5
Union: ['C101', 'C102', 'C103', 'C104', 'C105', 'C106', 'C107', 'C108', 'C109', 'C110', 'C111', 'C112', 'C113'] 13
Intersection: ['C103', 'C104', 'C105'] 3
Tuesday only: ['C109', 'C110', 'C111', 'C112', 'C113'] 5
monday_count : 8
tuesday_count : 8
repeat_customers : 3
repeat_rate_pct : 37.5
new_tuesday : 5
```
