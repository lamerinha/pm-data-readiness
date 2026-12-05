# Retention Policy: <domain or dataset>

**Owner:** <name, role>
**Last reviewed:** YYYY-MM-DD
**Applies to:** <tables, systems, vendors>

## 1. Retention table

| Data category | Purpose | Retention period | Basis | Deletion method |
|---|---|---|---|---|
| Raw events | product analytics | 400 days | contract | partition drop |
| Identified profiles | service delivery | account lifetime + 30 days | contract | hard delete |
| Support tickets | service history | 5 years | legal obligation | archive then delete |
| Marketing consent log | proof of consent | 5 years | legal obligation | immutable store |

## 2. Why these periods

One paragraph per category. "We keep it because we might need it" is not a
justification and will not survive an audit.

## 3. Deletion mechanics

- Scheduled job:
- Owner of the job:
- Verification: row count before and after, logged
- Backups: retention window and how deletion reaches them
- Third parties: how deletion is requested and confirmed

## 4. Data subject deletion

- Request channel:
- Who executes:
- SLA:
- Systems covered:
- Systems NOT covered, and why:

## 5. Exceptions

| Exception | Reason | Approved by | Expires |
|---|---|---|---|

## 6. Review

Retention is reviewed every 12 months. Next review:
