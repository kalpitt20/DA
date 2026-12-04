### Task 1: Text File Writing, Appending, and Reading (`upi_log.txt`)

**Code:**

```python
initial_logs = [
    "TXN1001,01/11/2026,Chai Corner,45.00,SUCCESS\n",
    "TXN1002,02/11/2026,Metro Mart,1250.50,SUCCESS\n",
    "TXN1003,03/11/2026,QuickCab,320.00,FAILED\n",
    "TXN1004,04/11/2026,Fresh Basket,840.75,SUCCESS\n",
    "TXN1005,05/11/2026,City Pharmacy,510.00,SUCCESS\n",
    "TXN1006,06/11/2026,Book Nook,699.00,FAILED\n",
    "TXN1007,07/11/2026,Chai Corner,60.00,SUCCESS\n",
    "TXN1008,08/11/2026,Green Grocers,415.25,SUCCESS\n",
    "TXN1009,09/11/2026,Metro Mart,2100.00,SUCCESS\n",
    "TXN1010,10/11/2026,QuickCab,280.00,SUCCESS\n"
]

# Write 10 lines in 'w' mode
with open('upi_log.txt', 'w', encoding='utf-8') as f:
    f.writelines(initial_logs)

extra_logs = [
    "TXN1011,11/11/2026,Fresh Basket,920.00,SUCCESS\n",
    "TXN1012,12/11/2026,City Pharmacy,150.00,FAILED\n"
]

# Append 2 more lines in 'a' mode
with open('upi_log.txt', 'a', encoding='utf-8') as f:
    f.writelines(extra_logs)

# Read back and print line count
with open('upi_log.txt', 'r', encoding='utf-8') as f:
    lines = f.readlines()

print(f"Total lines in upi_log.txt: {len(lines)}")
```

**Output:**

```text
Total lines in upi_log.txt: 12
```

### Task 2: CSV Writing and Reading (`upi_payments.csv`)

**Code:**

```python
import csv

header = ['txn_id', 'date', 'payee', 'amount_inr', 'status']
rows = [
    ['TXN1001', '01/11/2026', 'Chai Corner', 45.00, 'SUCCESS'],
    ['TXN1002', '02/11/2026', 'Metro Mart', 1250.50, 'SUCCESS'],
    ['TXN1003', '03/11/2026', 'QuickCab', 320.00, 'FAILED'],
    ['TXN1004', '04/11/2026', 'Fresh Basket', 840.75, 'SUCCESS'],
    ['TXN1005', '05/11/2026', 'City Pharmacy', 510.00, 'SUCCESS'],
    ['TXN1006', '06/11/2026', 'Book Nook', 699.00, 'FAILED'],
    ['TXN1007', '07/11/2026', 'Chai Corner', 60.00, 'SUCCESS'],
    ['TXN1008', '08/11/2026', 'Green Grocers', 415.25, 'SUCCESS'],
    ['TXN1009', '09/11/2026', 'Metro Mart', 2100.00, 'SUCCESS'],
    ['TXN1010', '10/11/2026', 'QuickCab', 280.00, 'SUCCESS'],
    ['TXN1011', '11/11/2026', 'Fresh Basket', 920.00, 'SUCCESS'],
    ['TXN1012', '12/11/2026', 'City Pharmacy', 150.00, 'FAILED']
]

# Write CSV with newline=''
with open('upi_payments.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.writer(f)
    writer.writerow(header)
    writer.writerows(rows)

# Read with DictReader and sum SUCCESS amounts
success_total = 0.0
with open('upi_payments.csv', 'r', newline='', encoding='utf-8') as f:
    reader = csv.DictReader(f)
    for row in reader:
        if row['status'] == 'SUCCESS':
            success_total += float(row['amount_inr'])

print(f"Total SUCCESS amount_inr: Rs {success_total:.2f}")
```

**Output:**

```text
Total SUCCESS amount_inr: Rs 6421.50
```

### Task 3: JSON Summary Generation and Loading (`payee_summary.json`)

**Code:**

```python
import json

payee_summary = {}

with open('upi_payments.csv', 'r', newline='', encoding='utf-8') as f:
    reader = csv.DictReader(f)
    for row in reader:
        if row['status'] == 'SUCCESS':
            payee = row['payee']
            amount = float(row['amount_inr'])
            payee_summary[payee] = round(payee_summary.get(payee, 0.0) + amount, 2)

# Save dictionary to JSON
with open('payee_summary.json', 'w', encoding='utf-8') as f:
    json.dump(payee_summary, f, indent=2)

# Load back from JSON
with open('payee_summary.json', 'r', encoding='utf-8') as f:
    loaded_summary = json.load(f)

top_payee = max(loaded_summary, key=loaded_summary.get)
print(f"Loaded Summary: {loaded_summary}")
print(f"Highest Total Payee: {top_payee} (Rs {loaded_summary[top_payee]:.2f})")
```

**Output:**

```text
Loaded Summary: {'Chai Corner': 105.0, 'Metro Mart': 3350.5, 'Fresh Basket': 1760.75, 'City Pharmacy': 510.0, 'Green Grocers': 415.25, 'QuickCab': 280.0}
Highest Total Payee: Metro Mart (Rs 3350.50)
```

### Task 4: Directory and File Operations with `pathlib`

**Code:**

```python
from pathlib import Path

output_dir = Path('upi_output')
output_dir.mkdir(exist_ok=True)

# Re-save the three files inside 'upi_output'
(output_dir / 'upi_log.txt').write_text(
    Path('upi_log.txt').read_text(encoding='utf-8'), encoding='utf-8'
)

with open(output_dir / 'upi_payments.csv', 'w', newline='', encoding='utf-8') as f:
    writer = csv.writer(f)
    writer.writerow(header)
    writer.writerows(rows)

with open(output_dir / 'payee_summary.json', 'w', encoding='utf-8') as f:
    json.dump(payee_summary, f, indent=2)

# Check .exists() and print file sizes from .stat().st_size
files_to_check = ['upi_log.txt', 'upi_payments.csv', 'payee_summary.json']
for filename in files_to_check:
    file_path = output_dir / filename
    print(f"{file_path} | Exists: {file_path.exists()} | Size: {file_path.stat().st_size} bytes")

# List CSV files using glob('*.csv')
csv_files = list(output_dir.glob('*.csv'))
print(f"\nCSV files in {output_dir}: {[f.name for f in csv_files]}")
```

**Output:**

```text
upi_output/upi_log.txt | Exists: True | Size: 534 bytes
upi_output/upi_payments.csv | Exists: True | Size: 569 bytes
upi_output/payee_summary.json | Exists: True | Size: 158 bytes

CSV files in upi_output: ['upi_payments.csv']
```