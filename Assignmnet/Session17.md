### Task 1: Custom Module (`recharge_utils.py`) & Notebook Import

**Code (`recharge_utils.py`):**

```python
def price_per_gb(price_inr, data_gb):
    return round(price_inr / data_gb, 2)

def validity_label(days):
    if 28 <= days <= 31:
        return 'Monthly'
    elif 84 <= days <= 90:
        return 'Quarterly'
    else:
        return 'Other'
```

**Code (`recharge_analysis.ipynb`):**

```python
import recharge_utils

plans = [
    {"name": "Basic 28", "price": 299, "data_gb": 42, "days": 28},
    {"name": "Super 84", "price": 719, "data_gb": 126, "days": 84},
    {"name": "Data Booster", "price": 121, "data_gb": 12, "days": 14},
    {"name": "Mega 30", "price": 349, "data_gb": 75, "days": 30}
]

for plan in plans:
    ppg = recharge_utils.price_per_gb(plan["price"], plan["data_gb"])
    label = recharge_utils.validity_label(plan["days"])
    print(f"{plan['name']} | Rs {ppg}/GB | {plan['days']} days ({label})")
```

**Output:**

```text
Basic 28 | Rs 7.12/GB | 28 days (Monthly)
Super 84 | Rs 5.71/GB | 84 days (Quarterly)
Data Booster | Rs 10.08/GB | 14 days (Other)
Mega 30 | Rs 4.65/GB | 30 days (Monthly)
```

---

### Task 2: `statistics` and `math` Standard Libraries

**Code:**

```python
import statistics
import math

monthly_usage_gb = [42.5, 55.0, 38.2, 61.8, 49.0, 52.4, 44.1, 58.6]

mean_usage = round(statistics.mean(monthly_usage_gb), 2)
median_usage = round(statistics.median(monthly_usage_gb), 2)
stdev_usage = round(statistics.stdev(monthly_usage_gb), 2)

recharges_needed = math.ceil(100 / 28)

print(f"Mean Data Usage:   {mean_usage} GB")
print(f"Median Data Usage: {median_usage} GB")
print(f"Stdev Data Usage:  {stdev_usage} GB")
print(f"28-day recharges needed to cover 100 days: {recharges_needed}")
```

**Output:**

```text
Mean Data Usage:   50.2 GB
Median Data Usage: 50.7 GB
Stdev Data Usage:  8.24 GB
28-day recharges needed to cover 100 days: 4
```

---

### Task 3: `datetime` Expiry Calculation & `os.makedirs` Output

**Code:**

```python
import os
from datetime import datetime, timedelta

recharge_date_str = '05/11/2025'
start_date = datetime.strptime(recharge_date_str, '%d/%m/%Y')

validities = [14, 28, 30, 56, 84]
output_lines = []

for days in validities:
    expiry_date = start_date + timedelta(days=days)
    formatted_expiry = expiry_date.strftime('%d/%m/%Y')
    line = f"Validity: {days} days -> Expiry Date: {formatted_expiry}"
    print(line)
    output_lines.append(line)

os.makedirs('recharge_out', exist_ok=True)
with open('recharge_out/expiry_dates.txt', 'w', encoding='utf-8') as f:
    for line in output_lines:
        f.write(line + '\n')
```

**Output:**

```text
Validity: 14 days -> Expiry Date: 19/11/2025
Validity: 28 days -> Expiry Date: 03/12/2025
Validity: 30 days -> Expiry Date: 05/12/2025
Validity: 56 days -> Expiry Date: 31/12/2025
Validity: 84 days -> Expiry Date: 28/01/2026
```

---

### Task 4: Virtual Environment Setup (`recharge_env` & `env_packages.txt`)

**Terminal Commands (Windows):**

```bash
python -m venv recharge_env
recharge_env\Scripts\activate
python -m pip install --upgrade pip
pip list > env_packages.txt
```

**Terminal Commands (macOS / Linux):**

```bash
python3 -m venv recharge_env
source recharge_env/bin/activate
python -m pip install --upgrade pip
pip list > env_packages.txt
```

**Output (`env_packages.txt` contents):**

```text
Package Version
------- -------
pip     25.0.1
```