# Task 1

```python
for distance_km in [0.8, 1.5, 6]:
    if distance_km <= 1.5:
        fare_inr = 30
    else:
        fare_inr = 30 + (distance_km - 1.5) * 14
    print("Distance:", distance_km, "km | Fare: Rs", fare_inr)
```

```
Distance: 0.8 km | Fare: Rs 30
Distance: 1.5 km | Fare: Rs 30
Distance: 6 km | Fare: Rs 93.0
```

# Task 2

```python
for distance_km in [0.8, 3, 8, 26]:
    if distance_km < 3:
        trip_label = "Short"
    elif distance_km <= 8:
        trip_label = "Medium"
    elif distance_km <= 25:
        trip_label = "Long"
    else:
        trip_label = "Outstation"
    print("Distance:", distance_km, "km | Trip:", trip_label)
```

```
Distance: 0.8 km | Trip: Short
Distance: 3 km | Trip: Medium
Distance: 8 km | Trip: Medium
Distance: 26 km | Trip: Outstation
```

# Task 3

```python
distance_km = 6

for hour_24, has_luggage in [(10, False), (14, True), (23, True), (4, False)]:
    if distance_km <= 1.5:
        fare_inr = 30
    else:
        fare_inr = 30 + (distance_km - 1.5) * 14

    if hour_24 >= 22 or hour_24 < 5:
        fare_inr = fare_inr * 1.25
        if has_luggage:
            fare_inr = fare_inr + 20

    print("Hour:", hour_24, "| Luggage:", has_luggage, "| Final fare: Rs", fare_inr)
```

```
Hour: 10 | Luggage: False | Final fare: Rs 93.0
Hour: 14 | Luggage: True | Final fare: Rs 93.0
Hour: 23 | Luggage: True | Final fare: Rs 136.25
Hour: 4 | Luggage: False | Final fare: Rs 116.25
```

# Task 4

```python
tests = [
    (1.0, 12, False, 30),
    (4.0, 12, False, 65.0),
    (10.0, 23, True, 206.25),
    (2.5, 2, False, 55.0),
    (0, 12, False, None),
]

for distance_km, hour_24, has_luggage, expected in tests:
    if distance_km <= 0:
        print("Invalid trip")
        result = None
    else:
        if distance_km <= 1.5:
            fare_inr = 30
        else:
            fare_inr = 30 + (distance_km - 1.5) * 14

        if hour_24 >= 22 or hour_24 < 5:
            fare_inr = fare_inr * 1.25
            if has_luggage:
                fare_inr = fare_inr + 20

        result = round(fare_inr, 2)

    if result == expected:
        status = "PASS"
    else:
        status = "FAIL"

    print("Distance:", distance_km, "| Expected:", expected, "| Program:", result, "|", status)
```

```
Distance: 1.0 | Expected: 30 | Program: 30 | PASS
Distance: 4.0 | Expected: 65.0 | Program: 65.0 | PASS
Distance: 10.0 | Expected: 206.25 | Program: 206.25 | PASS
Distance: 2.5 | Expected: 55.0 | Program: 55.0 | PASS
Invalid trip
Distance: 0 | Expected: None | Program: None | PASS
```

# Restart & Run All

```
Distance: 0.8 km | Fare: Rs 30
Distance: 1.5 km | Fare: Rs 30
Distance: 6 km | Fare: Rs 93.0
Distance: 0.8 km | Trip: Short
Distance: 3 km | Trip: Medium
Distance: 8 km | Trip: Medium
Distance: 26 km | Trip: Outstation
Hour: 10 | Luggage: False | Final fare: Rs 93.0
Hour: 14 | Luggage: True | Final fare: Rs 93.0
Hour: 23 | Luggage: True | Final fare: Rs 136.25
Hour: 4 | Luggage: False | Final fare: Rs 116.25
Distance: 1.0 | Expected: 30 | Program: 30 | PASS
Distance: 4.0 | Expected: 65.0 | Program: 65.0 | PASS
Distance: 10.0 | Expected: 206.25 | Program: 206.25 | PASS
Distance: 2.5 | Expected: 55.0 | Program: 55.0 | PASS
Invalid trip
Distance: 0 | Expected: None | Program: None | PASS
```
