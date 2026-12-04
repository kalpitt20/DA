# Task 1

```python
supplier_1 = "46.5"
supplier_2 = "120"
supplier_3 = "8.25"
supplier_4 = " 64 "
supplier_5 = "72.00"

print("Before float():")
print(repr(supplier_1), type(supplier_1))
print(repr(supplier_2), type(supplier_2))
print(repr(supplier_3), type(supplier_3))
print(repr(supplier_4), type(supplier_4))
print(repr(supplier_5), type(supplier_5))

price_1 = float(supplier_1)
price_2 = float(supplier_2)
price_3 = float(supplier_3)
price_4 = float(supplier_4)
price_5 = float(supplier_5)

print("After float():")
print(price_1, type(price_1))
print(price_2, type(price_2))
print(price_3, type(price_3))
print(price_4, type(price_4))
print(price_5, type(price_5))

total_price = price_1 + price_2 + price_3 + price_4 + price_5
print("Sum:", round(total_price, 2))
```

```
Before float():
'46.5' <class 'str'>
'120' <class 'str'>
'8.25' <class 'str'>
' 64 ' <class 'str'>
'72.00' <class 'str'>
After float():
46.5 <class 'float'>
120.0 <class 'float'>
8.25 <class 'float'>
64.0 <class 'float'>
72.0 <class 'float'>
Sum: 310.75
```

# Task 2

```python
# int("8.25")  # ValueError: invalid literal for int() with base 10: '8.25'

a = int(float("8.25"))
b = int(8.99)
c = round(8.99)

print("int(float('8.25')):", a, type(a))
print("int(8.99):", b, type(b))
print("round(8.99):", c, type(c))
```

```
int(float('8.25')): 8 <class 'int'>
int(8.99): 8 <class 'int'>
round(8.99): 9 <class 'int'>
```

# Task 3

```python
print("bool(0):", bool(0))
print("bool(0.0):", bool(0.0))
print('bool(""):', bool(""))
print('bool("0"):', bool("0"))
print('bool("False"):', bool("False"))

# stock level in kg
in_stock_a = bool(0)
# stock level in kg
in_stock_b = bool(18.5)

print("in_stock_a:", in_stock_a, type(in_stock_a))
print("in_stock_b:", in_stock_b, type(in_stock_b))
```

```
bool(0): False
bool(0.0): False
bool(""): False
bool("0"): True
bool("False"): True
in_stock_a: False <class 'bool'>
in_stock_b: True <class 'bool'>
```

# Task 4

```python
item_name = str("Basmati Rice")
price_inr = float("92.5")
quantity_kg = int("3")
is_organic = bool("True")

print("item_name |", item_name, "|", type(item_name))
print("price_inr |", price_inr, "|", type(price_inr))
print("quantity_kg |", quantity_kg, "|", type(quantity_kg))
print("is_organic |", is_organic, "|", type(is_organic))

line_total = price_inr * quantity_kg
print("Line total (Rs):", f"{line_total:.2f}")
```

```
item_name | Basmati Rice | <class 'str'>
price_inr | 92.5 | <class 'float'>
quantity_kg | 3 | <class 'int'>
is_organic | True | <class 'bool'>
Line total (Rs): 277.50
```

# Restart & Run All

```
Before float():
'46.5' <class 'str'>
'120' <class 'str'>
'8.25' <class 'str'>
' 64 ' <class 'str'>
'72.00' <class 'str'>
After float():
46.5 <class 'float'>
120.0 <class 'float'>
8.25 <class 'float'>
64.0 <class 'float'>
72.0 <class 'float'>
Sum: 310.75
int(float('8.25')): 8 <class 'int'>
int(8.99): 8 <class 'int'>
round(8.99): 9 <class 'int'>
bool(0): False
bool(0.0): False
bool(""): False
bool("0"): True
bool("False"): True
in_stock_a: False <class 'bool'>
in_stock_b: True <class 'bool'>
item_name | Basmati Rice | <class 'str'>
price_inr | 92.5 | <class 'float'>
quantity_kg | 3 | <class 'int'>
is_organic | True | <class 'bool'>
Line total (Rs): 277.50
```
