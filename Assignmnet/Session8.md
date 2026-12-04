# Task 1

```python
trip_distances = [0.8, 12.0, 15.0, 6.5, 18.5, 9.5, 10.0, 11.0, 7.5, 13.5, 8.0, 14.0]
fares = []

for trip_no, distance_km in enumerate(trip_distances, start=1):
    if distance_km <= 1.5:
        fare_inr = 30
    else:
        fare_inr = 30 + (distance_km - 1.5) * 14
    fares.append(fare_inr)
    print(f"Trip {trip_no}: {distance_km} km -> Rs {fare_inr}")
```

```
Trip 1: 0.8 km -> Rs 30
Trip 2: 12.0 km -> Rs 177.0
Trip 3: 15.0 km -> Rs 219.0
Trip 4: 6.5 km -> Rs 100.0
Trip 5: 18.5 km -> Rs 268.0
Trip 6: 9.5 km -> Rs 142.0
Trip 7: 10.0 km -> Rs 149.0
Trip 8: 11.0 km -> Rs 163.0
Trip 9: 7.5 km -> Rs 114.0
Trip 10: 13.5 km -> Rs 198.0
Trip 11: 8.0 km -> Rs 121.0
Trip 12: 14.0 km -> Rs 205.0
```

# Task 2

```python
earnings = 0
index = 0

while index < len(fares) and earnings < 1500:
    earnings = earnings + fares[index]
    index = index + 1

print("Trips needed:", index)
print("Final earnings: Rs", earnings)
```

```
Trips needed: 10
Final earnings: Rs 1560.0
```

# Task 3

```python
trip_distances[2] = 0
trip_distances[5] = 0
trip_distances[8] = 22.5
print(trip_distances)

for position, distance_km in enumerate(trip_distances, start=1):
    if distance_km == 0:
        print(f"Trip {position} skipped (cancelled)")
        continue
    if distance_km > 20:
        print(f"Trip above 20 km found at position {position}: {distance_km} km")
        break
```

```
[0.8, 12.0, 0, 6.5, 18.5, 0, 10.0, 11.0, 22.5, 13.5, 8.0, 14.0]
Trip 3 skipped (cancelled)
Trip 6 skipped (cancelled)
Trip above 20 km found at position 9: 22.5 km
```

# Task 4

```python
short_count = 0
medium_count = 0
long_count = 0
total_km = 0
total_fare = 0

for distance_km in trip_distances:
    if distance_km == 0:
        continue

    if distance_km < 3:
        short_count += 1
    elif distance_km <= 8:
        medium_count += 1
    else:
        long_count += 1

    if distance_km <= 1.5:
        fare_inr = 30
    else:
        fare_inr = 30 + (distance_km - 1.5) * 14

    total_km += distance_km
    total_fare += fare_inr

print("Short  (under 3 km)  |", short_count)
print("Medium (3 to 8 km)   |", medium_count)
print("Long   (above 8 km)  |", long_count)
print("Total km:", round(total_km, 2))
print("Total fare: Rs", round(total_fare, 2))
```

```
Short  (under 3 km)  | 1
Medium (3 to 8 km)   | 2
Long   (above 8 km)  | 7
Total km: 116.8
Total fare: Rs 1735.0
```

# Restart & Run All

```
Trip 1: 0.8 km -> Rs 30
Trip 2: 12.0 km -> Rs 177.0
Trip 3: 15.0 km -> Rs 219.0
Trip 4: 6.5 km -> Rs 100.0
Trip 5: 18.5 km -> Rs 268.0
Trip 6: 9.5 km -> Rs 142.0
Trip 7: 10.0 km -> Rs 149.0
Trip 8: 11.0 km -> Rs 163.0
Trip 9: 7.5 km -> Rs 114.0
Trip 10: 13.5 km -> Rs 198.0
Trip 11: 8.0 km -> Rs 121.0
Trip 12: 14.0 km -> Rs 205.0
Trips needed: 10
Final earnings: Rs 1560.0
[0.8, 12.0, 0, 6.5, 18.5, 0, 10.0, 11.0, 22.5, 13.5, 8.0, 14.0]
Trip 3 skipped (cancelled)
Trip 6 skipped (cancelled)
Trip above 20 km found at position 9: 22.5 km
Short  (under 3 km)  | 1
Medium (3 to 8 km)   | 2
Long   (above 8 km)  | 7
Total km: 116.8
Total fare: Rs 1735.0
```
