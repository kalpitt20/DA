### Task 1: Private Attribute `__reserve_price` with Getter and Setter

**Code:**

```python
class BikeListing:
    def __init__(self, model_name, reserve_price):
        self.model_name = model_name
        self.__reserve_price = 0
        self.set_reserve_price(reserve_price)

    def get_reserve_price(self):
        return self.__reserve_price

    def set_reserve_price(self, value):
        if value <= 0:
            raise ValueError("Reserve price must be greater than 0.")
        self.__reserve_price = value

listing1 = BikeListing("SwiftCruze 150", 35000)
print(f"Model: {listing1.model_name} | Reserve Price via Getter: Rs {listing1.get_reserve_price()}")

# print(listing1.__reserve_price)  # AttributeError: 'BikeListing' object has no attribute '__reserve_price'
```

**Output:**

```text
Model: SwiftCruze 150 | Reserve Price via Getter: Rs 35000
```

### Task 2: Using `@property` and `@reserve_price.setter`

**Code:**

```python
class BikeListing:
    def __init__(self, model_name, reserve_price):
        self.model_name = model_name
        self.reserve_price = reserve_price

    @property
    def reserve_price(self):
        return self.__reserve_price

    @reserve_price.setter
    def reserve_price(self, value):
        if value < 5000 or value > 200000:
            raise ValueError(f"Reserve price Rs {value} out of allowed range (5,000 - 200,000).")
        self.__reserve_price = value

listing = BikeListing("VoltGlide 125", 45000)

test_prices = [30000, 150000, 2500, 250000]

for price in test_prices:
    try:
        listing.reserve_price = price
        print(f"Price Rs {price}: ACCEPTED -> Updated to Rs {listing.reserve_price}")
    except ValueError as e:
        print(f"Price Rs {price}: {e}")
```

**Output:**

```text
Price Rs 30000: ACCEPTED -> Updated to Rs 30000
Price Rs 150000: ACCEPTED -> Updated to Rs 150000
Price Rs 2500: Reserve price Rs 2500 out of allowed range (5,000 - 200,000).
Price Rs 250000: Reserve price Rs 250000 out of allowed range (5,000 - 200,000).
```

### Task 3: Abstract Base Class `Listing(ABC)` and `final_price()`

**Code:**

```python
from abc import ABC, abstractmethod

class Listing(ABC):
    @abstractmethod
    def final_price(self):
        pass

# base_listing = Listing()  # TypeError: Can't instantiate abstract class Listing without an implementation for abstract method 'final_price'

class BikeListing(Listing):
    def __init__(self, model_name, reserve_price):
        self.model_name = model_name
        self.reserve_price = reserve_price

    @property
    def reserve_price(self):
        return self.__reserve_price

    @reserve_price.setter
    def reserve_price(self, value):
        if value < 5000 or value > 200000:
            raise ValueError(f"Reserve price Rs {value} out of allowed range (5,000 - 200,000).")
        self.__reserve_price = value

    def final_price(self):
        return round(self.reserve_price * 1.02, 2)

bike_listing = BikeListing("AeroSprint 200", 60000)
print(f"Model: {bike_listing.model_name}")
print(f"Reserve Price: Rs {bike_listing.reserve_price}")
print(f"Final Price (with 2% transfer fee): Rs {bike_listing.final_price()}")
```

**Output:**

```text
Model: AeroSprint 200
Reserve Price: Rs 60000
Final Price (with 2% transfer fee): Rs 61200.0
```

### Task 4: Property Validation Loop with 6 Reserve Prices

**Code:**

```python
test_values = [0, -100, 500, 5000, 30000, 250000]

for val in test_values:
    try:
        item = BikeListing("TestBike", val)
        print(f"Input Rs {val:<7} -> ACCEPTED | Final Price: Rs {item.final_price()}")
    except ValueError as e:
        print(f"Input Rs {val:<7} -> REJECTED ({e})")
```

**Output:**

```text
Input Rs 0       -> REJECTED (Reserve price Rs 0 out of allowed range (5,000 - 200,000).)
Input Rs -100    -> REJECTED (Reserve price Rs -100 out of allowed range (5,000 - 200,000).)
Input Rs 500     -> REJECTED (Reserve price Rs 500 out of allowed range (5,000 - 200,000).)
Input Rs 5000    -> ACCEPTED | Final Price: Rs 5100.0
Input Rs 30000   -> ACCEPTED | Final Price: Rs 30600.0
Input Rs 250000  -> REJECTED (Reserve price Rs 250000 out of allowed range (5,000 - 200,000).)
```