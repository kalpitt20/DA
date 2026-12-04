### Task 1: Member ID Iterator (`iter` & `next`)

**Code:**

```python
member_ids = ["GYM101", "GYM102", "GYM103", "GYM104", "GYM105", "GYM106"]

it = iter(member_ids)

for i in range(1, 7):
    print(f"Call {i}: {next(it)}")

end_result = next(it, 'END')
print(f"Call 7 (with default): {end_result}")
```

**Output:**

```text
Call 1: GYM101
Call 2: GYM102
Call 3: GYM103
Call 4: GYM104
Call 5: GYM105
Call 6: GYM106
Call 7 (with default): END
```

### Task 2: Parallel Lists with `zip()` and `enumerate()`

**Code:**

```python
names = ["Aarav", "Priya", "Rohan", "Sneha", "Vikram", "Ananya"]
plans = ["Monthly", "Yearly", "Quarterly", "Monthly", "Yearly", "Quarterly"]
fees = [1500, 14000, 4000, 1500, 14000, 4000]

for idx, (name, plan, fee) in enumerate(zip(names, plans, fees), start=1):
    print(f"{idx}. {name} - {plan} - Rs {fee}")

name_to_fee = dict(zip(names, fees))
print("\nName to Fee Dictionary:", name_to_fee)
```

**Output:**

```text
1. Aarav - Monthly - Rs 1500
2. Priya - Yearly - Rs 14000
3. Rohan - Quarterly - Rs 4000
4. Sneha - Monthly - Rs 1500
5. Vikram - Yearly - Rs 14000
6. Ananya - Quarterly - Rs 4000

Name to Fee Dictionary: {'Aarav': 1500, 'Priya': 14000, 'Rohan': 4000, 'Sneha': 1500, 'Vikram': 14000, 'Ananya': 4000}
```

### Task 3: Daily Check-ins Generator (`daily_checkins`)

**Code:**

```python
def daily_checkins(days):
    for day in range(1, days + 1):
        yield 40 + (day * 7) % 25

checkins_gen = daily_checkins(14)

first_three = [next(checkins_gen) for _ in range(3)]
print("First 3 days check-ins:", first_three)

remaining_days = []
for count in checkins_gen:
    remaining_days.append(count)

print("Remaining 11 days check-ins:", remaining_days)

total_checkins = sum(first_three) + sum(remaining_days)
print(f"Total 14-day check-ins: {total_checkins}")
```

**Output:**

```text
First 3 days check-ins: [47, 54, 61]
Remaining 11 days check-ins: [43, 50, 57, 64, 46, 53, 60, 42, 49, 56, 63]
Total 14-day check-ins: 745
```

### Task 4: Renewal Alerts Generator (`renewal_alerts`)

**Code:**

```python
def renewal_alerts(members):
    for member in members:
        if member["days_left"] <= 7:
            yield f"ALERT: {member['name']} ({member['id']}) has {member['days_left']} day(s) left!"

members_data = [
    {"id": "GYM101", "name": "Aarav", "days_left": 5},
    {"id": "GYM102", "name": "Priya", "days_left": 120},
    {"id": "GYM103", "name": "Rohan", "days_left": 2},
    {"id": "GYM104", "name": "Sneha", "days_left": 18},
    {"id": "GYM105", "name": "Vikram", "days_left": 7},
    {"id": "GYM106", "name": "Ananya", "days_left": 45},
    {"id": "GYM107", "name": "Kabir", "days_left": 1},
    {"id": "GYM108", "name": "Meera", "days_left": 12}
]

alerts_gen = renewal_alerts(members_data)
print("Generator object:", alerts_gen)
print("\nRenewal Alerts:")

alert_count = 0
for alert in alerts_gen:
    print(alert)
    alert_count += 1

print(f"\nTotal alerts yielded: {alert_count}")
```

**Output:**

```text
Generator object: <generator object renewal_alerts at 0x7f8b1c2d3e40>

Renewal Alerts:
ALERT: Aarav (GYM101) has 5 day(s) left!
ALERT: Rohan (GYM103) has 2 day(s) left!
ALERT: Vikram (GYM105) has 7 day(s) left!
ALERT: Kabir (GYM107) has 1 day(s) left!

Total alerts yielded: 4
```