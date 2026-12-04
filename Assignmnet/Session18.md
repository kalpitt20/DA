### Task 1: Create `fest_messages.txt` and Extract Valid Emails

**Code:**

```python
import re

messages = """1. Aarav Sharma | aarav.sharma@example.com | Phone: 9876543210 | Date: 14/02/2026 | Paid Rs 250
2. Priya Patel | priya_patel@example.com | Phone: 8765432109 | Date: 14/02/2026 | Paid Rs 500
3. Rohan Verma | rohan.verma@ | Phone: 7654321098 | Date: 15/02/2026 | Paid Rs 250
4. Sneha Iyer | sneha+fest@example.com | Phone: 6543210987 | Date: 15/02/2026 | Paid Rs 300
5. Vikram Singh | vikram-s@example.com | Phone: 9123456780 | Date: 16/02/2026 | Paid Rs 500
6. Ananya Das | ananya.example.com | Phone: 8234567891 | Date: 16/02/2026 | Paid Rs 250
7. Kabir Joshi | kabir.j99@example.com | Phone: 7345678902 | Date: 17/02/2026 | Paid Rs 400
8. Meera Nair | meera.nair@example.com | Phone: 6456789013 | Date: 17/02/2026 | Paid Rs 250
9. Arjun Reddy | arjun.reddy@example.com | Phone: 9567890124 | Date: 18/02/2026 | Paid Rs 500
10. Diya Menon | diya_m@example | Phone: 8678901235 | Date: 18/02/2026 | Paid Rs 300
11. Karan Malhotra | karan.m@example.com | Phone: 7789012346 | Date: 19/02/2026 | Paid Rs 250
12. Nisha Gupta | nisha.gupta@example.com | Phone: 6890123457 | Date: 19/02/2026 | Paid Rs 400
13. Siddharth Rao | sid.rao+26@example.com | Phone: 9901234568 | Date: 20/02/2026 | Paid Rs 500
14. Pooja Desai | pooja-desai@example.com | Phone: 8012345679 | Date: 20/02/2026 | Paid Rs 250
15. Devansh Kulkarni | dev.k@example.com | Phone: 7123456780 | Date: 21/02/2026 | Paid Rs 300
"""

with open('fest_messages.txt', 'w', encoding='utf-8') as f:
    f.write(messages)

with open('fest_messages.txt', 'r', encoding='utf-8') as f:
    text = f.read()

email_pattern = r'[\w.+-]+@[\w-]+\.[\w.]+'
valid_emails = re.findall(email_pattern, text)

print("Extracted Valid Emails:")
for email in valid_emails:
    print(f" - {email}")
print(f"\nTotal Valid Emails Found: {len(valid_emails)}")
```

**Output:**

```text
Extracted Valid Emails:
 - aarav.sharma@example.com
 - priya_patel@example.com
 - sneha+fest@example.com
 - vikram-s@example.com
 - kabir.j99@example.com
 - meera.nair@example.com
 - arjun.reddy@example.com
 - karan.m@example.com
 - nisha.gupta@example.com
 - sid.rao+26@example.com
 - pooja-desai@example.com
 - dev.k@example.com

Total Valid Emails Found: 12
```

### Task 2: Count Mobile Numbers & Find First Matching Date

**Code:**

```python
phone_pattern = r'\b[6-9]\d{9}\b'
phones = re.findall(phone_pattern, text)
print(f"Total 10-digit Mobile Numbers Found: {len(phones)}")

date_pattern = r'\d{2}/\d{2}/\d{4}'
with open('fest_messages.txt', 'r', encoding='utf-8') as f:
    for line_num, line in enumerate(f, start=1):
        match = re.search(date_pattern, line)
        if match:
            print(f"First matching date: '{match.group()}' found on line {line_num}")
            break
```

**Output:**

```text
Total 10-digit Mobile Numbers Found: 15
First matching date: '14/02/2026' found on line 1
```

### Task 3: Mask Phone Numbers with `re.sub()`

**Code:**

```python
masked_text = re.sub(r'\b[6-9]\d{5}(\d{4})\b', r'XXXXXX\1', text)

with open('fest_messages_masked.txt', 'w', encoding='utf-8') as f:
    f.write(masked_text)

print("Preview of fest_messages_masked.txt (first 3 lines):")
for line in masked_text.splitlines()[:3]:
    print(line)
```

**Output:**

```text
Preview of fest_messages_masked.txt (first 3 lines):
1. Aarav Sharma | aarav.sharma@example.com | Phone: XXXXXX3210 | Date: 14/02/2026 | Paid Rs 250
2. Priya Patel | priya_patel@example.com | Phone: XXXXXX2109 | Date: 14/02/2026 | Paid Rs 500
3. Rohan Verma | rohan.verma@ | Phone: XXXXXX1098 | Date: 15/02/2026 | Paid Rs 250
```

### Task 4: Extract Ticket Revenue & Save `fest_summary.json`

**Code:**

```python
import json

amount_strings = re.findall(r'Rs\s?(\d+)', text)
amounts = [int(amt) for amt in amount_strings]

total_revenue = sum(amounts)
ticket_count = len(amounts)

print(f"Ticket Count: {ticket_count}")
print(f"Total Ticket Revenue: Rs {total_revenue}")

fest_summary = {
    "valid_emails_count": len(valid_emails),
    "phone_numbers_count": len(phones),
    "total_ticket_revenue": total_revenue
}

with open('fest_summary.json', 'w', encoding='utf-8') as f:
    json.dump(fest_summary, f, indent=2)

print("\nSaved fest_summary.json:")
print(json.dumps(fest_summary, indent=2))
```

**Output:**

```text
Ticket Count: 15
Total Ticket Revenue: Rs 5200

Saved fest_summary.json:
{
  "valid_emails_count": 12,
  "phone_numbers_count": 15,
  "total_ticket_revenue": 5200
}
```