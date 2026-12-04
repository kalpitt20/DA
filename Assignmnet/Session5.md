# Task 1

```python
order_ids = ["T101", "T102", "T103", "T104", "T105", "T106", "T107", "T108"]
print(order_ids)
print(len(order_ids))

order_ids.append("T109")
print(order_ids)
print(len(order_ids))

order_ids.extend(["T110", "T111"])
print(order_ids)
print(len(order_ids))

removed = order_ids.pop()
print("Removed:", removed)
print(order_ids)
print(len(order_ids))
```

```
['T101', 'T102', 'T103', 'T104', 'T105', 'T106', 'T107', 'T108']
8
['T101', 'T102', 'T103', 'T104', 'T105', 'T106', 'T107', 'T108', 'T109']
9
['T101', 'T102', 'T103', 'T104', 'T105', 'T106', 'T107', 'T108', 'T109', 'T110', 'T111']
11
Removed: T111
['T101', 'T102', 'T103', 'T104', 'T105', 'T106', 'T107', 'T108', 'T109', 'T110']
10
```

# Task 2

```python
delivery_minutes = [32, 47, 25, 51, 38, 29, 44, 22]

fastest = min(delivery_minutes)
slowest = max(delivery_minutes)
average = round(sum(delivery_minutes) / len(delivery_minutes), 1)

print("Fastest:", fastest)
print("Slowest:", slowest)
print("Average:", average)
print("3 slowest:", sorted(delivery_minutes, reverse=True)[:3])
```

```
Fastest: 22
Slowest: 51
Average: 36.0
3 slowest: [51, 47, 44]
```

# Task 3

```python
order_records = [
    ("T101", "Satellite", "Lunch"),
    ("T102", "Vastrapur", "Dinner"),
    ("T103", "Bopal", "Lunch"),
    ("T104", "Satellite", "Dinner"),
    ("T105", "Bopal", "Lunch"),
]
```

```python
order_records[0][1] = 'Bopal'
```

```
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[6], line 1
----> 1 order_records[0][1] = 'Bopal'

TypeError: 'tuple' object does not support item assignment
```

```python
# order_records[0][1] = 'Bopal'  # TypeError: 'tuple' object does not support item assignment
```

```python
old_record = order_records[0]
new_record = old_record[:1] + ("Bopal",) + old_record[2:]
order_records[0] = new_record

print(order_records[0])
```

```
('T101', 'Bopal', 'Lunch')
```

# Task 4

```python
AREAS = ("Satellite", "Vastrapur", "Bopal")
print("Bopal" in AREAS)

summary = (len(delivery_minutes), fastest, slowest, average)
print(summary)

total_orders, fastest_time, slowest_time, average_time = summary
print("Orders:", total_orders)
print("Fastest:", fastest_time)
print("Slowest:", slowest_time)
print("Average:", average_time)
```

```
True
(8, 22, 51, 36.0)
Orders: 8
Fastest: 22
Slowest: 51
Average: 36.0
```

# Restart & Run All

```
['T101', 'T102', 'T103', 'T104', 'T105', 'T106', 'T107', 'T108']
8
['T101', 'T102', 'T103', 'T104', 'T105', 'T106', 'T107', 'T108', 'T109']
9
['T101', 'T102', 'T103', 'T104', 'T105', 'T106', 'T107', 'T108', 'T109', 'T110', 'T111']
11
Removed: T111
['T101', 'T102', 'T103', 'T104', 'T105', 'T106', 'T107', 'T108', 'T109', 'T110']
10
Fastest: 22
Slowest: 51
Average: 36.0
3 slowest: [51, 47, 44]
('T101', 'Bopal', 'Lunch')
True
(8, 22, 51, 36.0)
Orders: 8
Fastest: 22
Slowest: 51
Average: 36.0
```
