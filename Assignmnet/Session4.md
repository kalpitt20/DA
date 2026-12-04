# Task 1

```python
item_1 = " toor-DAL 1kg "
item_2 = "SUGAR (loose)"
item_3 = " aashirvaad atta-10KG"
item_4 = "tata-salt 1kg "

clean_1 = item_1.strip().replace("-", " ").title()
clean_2 = item_2.strip().replace("-", " ").title()
clean_3 = item_3.strip().replace("-", " ").title()
clean_4 = item_4.strip().replace("-", " ").title()

print(clean_1)
print(clean_2)
print(clean_3)
print(clean_4)
```

```
Toor Dal 1Kg
Sugar (Loose)
Aashirvaad Atta 10Kg
Tata Salt 1Kg
```

# Task 2

```python
record = "Toor Dal|1|168|42"
parts = record.split("|")

item = parts[0]
pack_kg = int(parts[1])
price_inr = int(parts[2])
stock = int(parts[3])
unit = "KG"

print(f"{item.upper()} comes in a {pack_kg} {unit.lower()} pack at Rs {price_inr} with {stock} packs in stock.")
```

```
TOOR DAL comes in a 1 kg pack at Rs 168 with 42 packs in stock.
```

# Task 3

```python
sku = "KIR-2025-GUJ-00123"

year = sku[4:8]
state_code = sku[9:12]
serial_number = sku[-5:]

print("Year:", year)
print("State code:", state_code)
print("Serial number:", serial_number)
print("Reversed SKU:", sku[::-1])
```

```
Year: 2025
State code: GUJ
Serial number: 00123
Reversed SKU: 32100-JUG-5202-RIK
```

# Task 4

```python
item_1, qty_1, amount_1 = "Toor Dal", 10, 1680.00
item_2, qty_2, amount_2 = "Sugar (Loose)", 5, 232.50
item_3, qty_3, amount_3 = "Aashirvaad Atta", 1, 480.00
item_4, qty_4, amount_4 = "Tata Salt", 3, 84.00

print(f"{item_1:<15}{qty_1:6}{amount_1:10,.2f}")
print(f"{item_2:<15}{qty_2:6}{amount_2:10,.2f}")
print(f"{item_3:<15}{qty_3:6}{amount_3:10,.2f}")
print(f"{item_4:<15}{qty_4:6}{amount_4:10,.2f}")

total = amount_1 + amount_2 + amount_3 + amount_4
print("{:<21}{:10,.2f}".format("Total", total))
```

```
Toor Dal           10  1,680.00
Sugar (Loose)       5    232.50
Aashirvaad Atta     1    480.00
Tata Salt           3     84.00
Total                  2,476.50
```

# Restart & Run All

```
Toor Dal 1Kg
Sugar (Loose)
Aashirvaad Atta 10Kg
Tata Salt 1Kg
TOOR DAL comes in a 1 kg pack at Rs 168 with 42 packs in stock.
Year: 2025
State code: GUJ
Serial number: 00123
Reversed SKU: 32100-JUG-5202-RIK
Toor Dal           10  1,680.00
Sugar (Loose)       5    232.50
Aashirvaad Atta     1    480.00
Tata Salt           3     84.00
Total                  2,476.50
```
