### Task 1: Define `class Bike` and Create 3 Objects

**Code:**

```python
class Bike:
    def __init__(self, model_name, year, km_driven, price_inr):
        self.model_name = model_name
        self.year = year
        self.km_driven = km_driven
        self.price_inr = price_inr

bike1 = Bike("SwiftCruze 150", 2018, 32500, 38000)
bike2 = Bike("VoltGlide 125", 2021, 14200, 54000)
bike3 = Bike("AeroSprint 200", 2023, 8900, 76000)

for bike in [bike1, bike2, bike3]:
    print(f"Model: {bike.model_name} | Year: {bike.year} | KM Driven: {bike.km_driven} | Price: Rs {bike.price_inr}")
```

**Output:**

```text
Model: SwiftCruze 150 | Year: 2018 | KM Driven: 32500 | Price: Rs 38000
Model: VoltGlide 125 | Year: 2021 | KM Driven: 14200 | Price: Rs 54000
Model: AeroSprint 200 | Year: 2023 | KM Driven: 8900 | Price: Rs 76000
```

### Task 2: Add `age()`, `is_budget()`, and `description()` Methods

**Code:**

```python
class Bike:
    def __init__(self, model_name, year, km_driven, price_inr):
        self.model_name = model_name
        self.year = year
        self.km_driven = km_driven
        self.price_inr = price_inr

    def age(self, current_year=2026):
        return current_year - self.year

    def is_budget(self):
        return self.price_inr < 40000

    def description(self):
        return f"{self.model_name} ({self.year}) priced at Rs {self.price_inr}"

bike1 = Bike("SwiftCruze 150", 2017, 36000, 34500)
bike2 = Bike("VoltGlide 125", 2020, 19500, 48000)
bike3 = Bike("AeroSprint 200", 2022, 11200, 71000)

for bike in [bike1, bike2, bike3]:
    print(f"Age: {bike.age()} yrs | Budget: {bike.is_budget()} | Description: {bike.description()}")
```

**Output:**

```text
Age: 9 yrs | Budget: True | Description: SwiftCruze 150 (2017) priced at Rs 34500
Age: 6 yrs | Budget: False | Description: VoltGlide 125 (2020) priced at Rs 48000
Age: 4 yrs | Budget: False | Description: AeroSprint 200 (2022) priced at Rs 71000
```

### Task 3: Add Class Attribute `dealer_name` and `apply_discount()` Method

**Code:**

```python
class Bike:
    dealer_name = "Metro Two-Wheelers"

    def __init__(self, model_name, year, km_driven, price_inr):
        self.model_name = model_name
        self.year = year
        self.km_driven = km_driven
        self.price_inr = price_inr

    def age(self, current_year=2026):
        return current_year - self.year

    def is_budget(self):
        return self.price_inr < 40000

    def description(self):
        return f"{self.model_name} ({self.year}) priced at Rs {self.price_inr}"

    def apply_discount(self, percent):
        discount = self.price_inr * (percent / 100)
        self.price_inr = round(self.price_inr - discount)
        return self.price_inr

target_bike = Bike("AeroSprint 200", 2022, 11200, 71000)

print(f"Dealer: {Bike.dealer_name}")
print(f"Price before 10% discount: Rs {target_bike.price_inr}")
discounted_price = target_bike.apply_discount(10)
print(f"Price after 10% discount:  Rs {discounted_price}")
```

**Output:**

```text
Dealer: Metro Two-Wheelers
Price before 10% discount: Rs 71000
Price after 10% discount:  Rs 63900
```

### Task 4: Inventory Analysis Across 8 `Bike` Objects

**Code:**

```python
inventory = [
    Bike("SwiftCruze 150", 2016, 44000, 27500),
    Bike("VoltGlide 125", 2021, 15000, 52000),
    Bike("AeroSprint 200", 2023, 7500, 78000),
    Bike("UrbanZip 110", 2018, 31000, 33000),
    Bike("TrailBlaze 180", 2020, 22400, 59500),
    Bike("EcoRide 100", 2017, 39800, 29000),
    Bike("ThunderBolt 220", 2022, 12100, 74500),
    Bike("CityStar 125", 2019, 26500, 39500)
]

total_price = 0
budget_count = 0
oldest_bike = inventory[0]

for bike in inventory:
    total_price += bike.price_inr
    if bike.is_budget():
        budget_count += 1
    if bike.year < oldest_bike.year:
        oldest_bike = bike

average_price = round(total_price / len(inventory), 2)

print(f"Dealer: {Bike.dealer_name}")
print(f"Average Bike Price: Rs {average_price}")
print(f"Oldest Bike: {oldest_bike.description()}")
print(f"Number of Budget Bikes (< Rs 40,000): {budget_count}")
```

**Output:**

```text
Dealer: Metro Two-Wheelers
Average Bike Price: Rs 49125.0
Oldest Bike: SwiftCruze 150 (2016) priced at Rs 27500
Number of Budget Bikes (< Rs 40,000): 4
```