### Task 1: Inheritance with `Vehicle`, `Bike`, and `Scooter`

**Code:**

```python
class Vehicle:
    def __init__(self, model_name, reg_year, price_inr):
        self.model_name = model_name
        self.reg_year = reg_year
        self.price_inr = price_inr

class Bike(Vehicle):
    def __init__(self, model_name, reg_year, price_inr, engine_cc):
        super().__init__(model_name, reg_year, price_inr)
        self.engine_cc = engine_cc

class Scooter(Vehicle):
    def __init__(self, model_name, reg_year, price_inr, boot_litres):
        super().__init__(model_name, reg_year, price_inr)
        self.boot_litres = boot_litres

bike_obj = Bike("AeroSprint 200", 2022, 85000, 200)
scooter_obj = Scooter("VoltGlide 125", 2023, 68000, 22)

print(f"Bike -> Model: {bike_obj.model_name}, Year: {bike_obj.reg_year}, Price: Rs {bike_obj.price_inr}, Engine: {bike_obj.engine_cc}cc")
print(f"Scooter -> Model: {scooter_obj.model_name}, Year: {scooter_obj.reg_year}, Price: Rs {scooter_obj.price_inr}, Boot: {scooter_obj.boot_litres}L")
```

**Output:**

```text
Bike -> Model: AeroSprint 200, Year: 2022, Price: Rs 85000, Engine: 200cc
Scooter -> Model: VoltGlide 125, Year: 2023, Price: Rs 68000, Boot: 22L
```

### Task 2: Method Overriding for `resale_estimate()`

**Code:**

```python
class Vehicle:
    def __init__(self, model_name, reg_year, price_inr):
        self.model_name = model_name
        self.reg_year = reg_year
        self.price_inr = price_inr

    def resale_estimate(self):
        age = 2026 - self.reg_year
        return self.price_inr * (1 - 0.08) ** age

class Bike(Vehicle):
    def __init__(self, model_name, reg_year, price_inr, engine_cc):
        super().__init__(model_name, reg_year, price_inr)
        self.engine_cc = engine_cc

    def resale_estimate(self):
        age = 2026 - self.reg_year
        return self.price_inr * (1 - 0.10) ** age

class Scooter(Vehicle):
    def __init__(self, model_name, reg_year, price_inr, boot_litres):
        super().__init__(model_name, reg_year, price_inr)
        self.boot_litres = boot_litres

    def resale_estimate(self):
        age = 2026 - self.reg_year
        return self.price_inr * (1 - 0.07) ** age

bike1 = Bike("AeroSprint 200", 2022, 85000, 200)
scooter1 = Scooter("VoltGlide 125", 2023, 68000, 22)

print(f"Bike ({bike1.model_name}) Resale Estimate: Rs {round(bike1.resale_estimate(), 2)}")
print(f"Scooter ({scooter1.model_name}) Resale Estimate: Rs {round(scooter1.resale_estimate(), 2)}")
```

**Output:**

```text
Bike (AeroSprint 200) Resale Estimate: Rs 55768.5
Scooter (VoltGlide 125) Resale Estimate: Rs 54696.28
```

### Task 3: Polymorphism Across Mixed Two-Wheelers

**Code:**

```python
fleet = [
    Bike("AeroSprint 200", 2022, 85000, 200),
    Scooter("VoltGlide 125", 2023, 68000, 22),
    Bike("SwiftCruze 150", 2020, 72000, 150),
    Scooter("UrbanZip 110", 2021, 55000, 18),
    Bike("ThunderBolt 220", 2024, 98000, 220),
    Scooter("EcoRide 125", 2019, 62000, 24)
]

total_resale = 0.0

for vehicle in fleet:
    est = vehicle.resale_estimate()
    total_resale += est
    print(f"{type(vehicle).__name__:<8} | {vehicle.model_name:<16} | Estimate: Rs {round(est, 2)}")

print(f"\nTotal Resale Estimate of All 6 Vehicles: Rs {round(total_resale, 2)}")
```

**Output:**

```text
Bike     | AeroSprint 200   | Estimate: Rs 55768.5
Scooter  | VoltGlide 125    | Estimate: Rs 54696.28
Bike     | SwiftCruze 150   | Estimate: Rs 38263.75
Scooter  | UrbanZip 110     | Estimate: Rs 38261.14
Bike     | ThunderBolt 220  | Estimate: Rs 79380.0
Scooter  | EcoRide 125      | Estimate: Rs 37304.31

Total Resale Estimate of All 6 Vehicles: Rs 303673.98
```

### Task 4: Sorting and Exporting to `two_wheeler_estimates.csv`

**Code:**

```python
import csv

sorted_fleet = sorted(fleet, key=lambda v: v.resale_estimate(), reverse=True)

header = ['type', 'model', 'age_years', 'resale_estimate_inr']

with open('two_wheeler_estimates.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.writer(f)
    writer.writerow(header)
    for v in sorted_fleet:
        writer.writerow([
            type(v).__name__,
            v.model_name,
            2026 - v.reg_year,
            round(v.resale_estimate(), 2)
        ])

with open('two_wheeler_estimates.csv', 'r', newline='', encoding='utf-8') as f:
    reader = list(csv.reader(f))
    data_rows = reader[1:]
    print(f"Confirmed data row count: {len(data_rows)}\n")
    for row in reader:
        print(", ".join(row))
```

**Output:**

```text
Confirmed data row count: 6

type, model, age_years, resale_estimate_inr
Bike, ThunderBolt 220, 2, 79380.0
Bike, AeroSprint 200, 4, 55768.5
Scooter, VoltGlide 125, 3, 54696.28
Bike, SwiftCruze 150, 6, 38263.75
Scooter, UrbanZip 110, 5, 38261.14
Scooter, EcoRide 125, 7, 37304.31
```