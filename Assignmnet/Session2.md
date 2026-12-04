# Task 1

```python
# unit: text
store_name = "Shree Ganesh Kirana Store"
# unit: text
item_name = "Rice"
# unit: rupees per kg
price_inr = 46
# unit: kilograms
quantity_kg = 12.5
# unit: True/False
is_organic = False
# unit: percent
gst_percent = 5

print("store_name:", store_name)
print("item_name:", item_name)
print("price_inr:", price_inr)
print("quantity_kg:", quantity_kg)
print("is_organic:", is_organic)
print("gst_percent:", gst_percent)

item_name = 101
print("item_name:", item_name)
```

```
store_name: Shree Ganesh Kirana Store
item_name: Rice
price_inr: 46
quantity_kg: 12.5
is_organic: False
gst_percent: 5
item_name: 101
```

# Task 2

```python
"""
Calculates basic, GST and final amount
for 12.5 kg rice at Rs 46 per kg with 5% GST
and prints each amount rounded to 2 decimals.
"""
basic_amount = price_inr * quantity_kg
gst_amount = basic_amount * gst_percent / 100
final_amount = basic_amount + gst_amount

print("Basic amount (Rs):", round(basic_amount, 2))
print("GST amount (Rs):", round(gst_amount, 2))
print("Final amount (Rs):", round(final_amount, 2))
```

```
Basic amount (Rs): 575.0
GST amount (Rs): 28.75
Final amount (Rs): 603.75
```

# Task 3

### SyntaxError cell

```python
2nd_item = "Sugar"
print(2nd_item)
```

```
  Cell In[3], line 1
    2nd_item = "Sugar"
    ^
SyntaxError: invalid decimal literal
```

### IndentationError cell

```python
print("Stock check")
    print("Rice available")
```

```
  Cell In[4], line 3
    print("Rice available")
IndentationError: unexpected indent
```

### Fixed SyntaxError cell

```python
# fixed: renamed 2nd_item to second_item (a name cannot start with a digit)
second_item = "Sugar"
print(second_item)
```

```
Sugar
```

### Fixed IndentationError cell

```python
print("Stock check")
print("Rice available")  # fixed: removed the extra indentation
```

```
Stock check
Rice available
```

### Restart & Run All

```
store_name: Shree Ganesh Kirana Store
item_name: Rice
price_inr: 46
quantity_kg: 12.5
is_organic: False
gst_percent: 5
item_name: 101
Basic amount (Rs): 575.0
GST amount (Rs): 28.75
Final amount (Rs): 603.75
Sugar
Stock check
Rice available
```
