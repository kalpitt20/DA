### Task 1: Safe String-to-Float Conversion (`safe_amount`)

**Code:**

```python
def safe_amount(text):
    try:
        return float(text)
    except ValueError:
        return None

test_values = ["250", "1,200", "abc", "", "75.5"]

for val in test_values:
    print(f"Input: {val!r:8} -> Result: {safe_amount(val)}")
```

**Output:**

```text
Input: '250'    -> Result: 250.0
Input: '1,200'  -> Result: None
Input: 'abc'    -> Result: None
Input: ''       -> Result: None
Input: '75.5'   -> Result: 75.5
```

### Task 2: File Reading with `try / except / else / finally`

**Code:**

```python
import csv

def check_payment_file(file_path):
    try:
        f = open(file_path, 'r', newline='', encoding='utf-8')
    except FileNotFoundError:
        print(f"Error: File '{file_path}' was not found.")
    else:
        with f:
            reader = list(csv.reader(f))
            # Subtract 1 to exclude the header row
            row_count = len(reader) - 1 if reader else 0
            print(f"Success: Read {row_count} data rows from '{file_path}'.")
    finally:
        print("file check done\n")

# Test with correct filename and misspelled filename
check_payment_file('upi_payments.csv')
check_payment_file('upi_paymnts.csv')
```

**Output:**

```text
Success: Read 12 data rows from 'upi_payments.csv'.
file check done

Error: File 'upi_paymnts.csv' was not found.
file check done
```

### Task 3: Custom Exception `InvalidUpiId` and Validation

**Code:**

```python
class InvalidUpiId(Exception):
    pass

def validate_upi_id(upi_id):
    if not upi_id:
        raise InvalidUpiId("UPI ID cannot be empty.")
    if '@' not in upi_id:
        raise InvalidUpiId(f"Missing '@' symbol in '{upi_id}'.")
    if upi_id.count('@') > 1:
        raise InvalidUpiId(f"Multiple '@' symbols found in '{upi_id}'.")
    return True

test_ids = [
    "chaishop@upi",
    "",
    "metromart.okaxis",
    "user@@bank",
    "rahul99@paytm"
]

for uid in test_ids:
    try:
        validate_upi_id(uid)
        print(f"'{uid}' -> VALID")
    except InvalidUpiId as e:
        print(f"'{uid}' -> INVALID: {e}")
```

**Output:**

```text
'chaishop@upi' -> VALID
'' -> INVALID: UPI ID cannot be empty.
'metromart.okaxis' -> INVALID: Missing '@' symbol in 'metromart.okaxis'.
'user@@bank' -> INVALID: Multiple '@' symbols found in 'user@@bank'.
'rahul99@paytm' -> VALID
```

### Task 4: Success Rate Calculation and Batch Payment Processing

**Code:**

```python
def success_rate(success, total):
    try:
        return round((success / total) * 100, 2)
    except ZeroDivisionError:
        return 0.0

def process_payments(rows):
    good_count = 0
    bad_rows = []

    for row in rows:
        txn_id, upi_id, amount_str, status = row
        amount = safe_amount(amount_str)
        try:
            validate_upi_id(upi_id)
            if amount is None:
                raise ValueError(f"Invalid amount '{amount_str}'")
            good_count += 1
        except (InvalidUpiId, ValueError) as e:
            bad_rows.append(f"{txn_id},{upi_id},{amount_str},{status} | Reason: {e}")

    with open('bad_rows.txt', 'w', encoding='utf-8') as f:
        for line in bad_rows:
            f.write(line + '\n')

    total_rows = len(rows)
    bad_count = len(bad_rows)
    rate = success_rate(good_count, total_rows)

    print("--- Payment Processing Summary ---")
    print(f"Total Rows Processed: {total_rows}")
    print(f"Good Rows:            {good_count}")
    print(f"Bad Rows:             {bad_count}")
    print(f"Valid Row Rate:       {rate}%")
    print("Bad rows saved to 'bad_rows.txt'.")

sample_rows = [
    ("TXN01", "chaishop@upi", "45.00", "SUCCESS"),
    ("TXN02", "metromart@okicici", "1250.50", "SUCCESS"),
    ("TXN03", "quickcab.upi", "320.00", "FAILED"),          # Bad: missing @
    ("TXN04", "freshbasket@ybl", "840.75", "SUCCESS"),
    ("TXN05", "citypharma@oksbi", "five_hundred", "SUCCESS"), # Bad: invalid amount
    ("TXN06", "booknook@axl", "699.00", "FAILED"),
    ("TXN07", "greengrocers@upi", "415.25", "SUCCESS"),
    ("TXN08", "invalid@@upi", "200.00", "FAILED"),          # Bad: multiple @
    ("TXN09", "arjun@paytm", "280.00", "SUCCESS"),
    ("TXN10", "diya@okhdfc", "920.00", "SUCCESS")
]

process_payments(sample_rows)
```

**Output:**

```text
--- Payment Processing Summary ---
Total Rows Processed: 10
Good Rows:            7
Bad Rows:             3
Valid Row Rate:       70.0%
Bad rows saved to 'bad_rows.txt'.
```