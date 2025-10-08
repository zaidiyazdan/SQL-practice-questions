
---

# 🧩 **Question: Monthly Merchant Balance**

Find the **running balance** for each merchant per month.

* Each row represents a transaction.
* **Deposits** add to the balance, and **withdrawals** subtract from it.
* You must compute the **cumulative balance** for each merchant for every month, ordered by transaction date.

---

# **Input Table: `transactions`**

| transaction_id | merchant_id | amount | transaction_date | type       |
| -------------- | ----------- | ------ | ---------------- | ---------- |
| T001           | M001        | 5000   | 2025-09-28       | deposit    |
| T002           | M001        | 1500   | 2025-09-29       | withdrawal |
| T003           | M001        | 2000   | 2025-09-30       | deposit    |
| T004           | M001        | 1000   | 2025-09-30       | withdrawal |
| T005           | M002        | 3000   | 2025-10-01       | deposit    |
| T006           | M002        | 2500   | 2025-10-01       | withdrawal |
| T007           | M002        | 4000   | 2025-10-02       | deposit    |
| T008           | M002        | 1200   | 2025-10-02       | withdrawal |

---

# **Output Table**

| merchant_id | transaction_date | balance |
| ----------- | ---------------- | ------- |
| M001        | 2025-09-28       | 5000    |
| M001        | 2025-09-29       | 3500    |
| M001        | 2025-09-30       | 4500    |
| M002        | 2025-10-01       | 500     |
| M002        | 2025-10-02       | 3300    |

---

# ⚙️ **Steps (Point-by-Point Explanation)**

1. **Extract Month (CTE `a`)**

   * Convert `transaction_date` into `YYYY-MM-01` format using `DATE_FORMAT()`.
   * This acts as the *month identifier* for partitioning later.
   * Select `merchant_id`, `amount`, `type`, and `transaction_date` for downstream processing.

2. **Compute Signed Amounts**

   * Using `CASE WHEN`:

     * `deposit` → positive amount
     * `withdrawal` → negative amount

3. **Use Window Function**

   * Apply `SUM(...) OVER(...)` for cumulative total:

     * `PARTITION BY merchant_id, month` ensures running total is independent for each merchant and month.
     * `ORDER BY transaction_date` ensures the cumulative sum grows in chronological order.
     * `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` makes the running total accumulate from the first transaction of the month to the current one.

4. **Final Selection**

   * Return `merchant_id`, `transaction_date`, and the calculated running `balance`.

---

# ✅ **Final Query**

```sql
WITH a AS (
  SELECT
    merchant_id,
    DATE_FORMAT(transaction_date, '%Y-%m-01') AS month,
    amount,
    type,
    transaction_date
  FROM transactions
)
SELECT
  merchant_id,
  transaction_date,
  SUM(
    CASE 
      WHEN type = 'deposit' THEN amount
      ELSE -1 * amount
    END
  ) OVER (
    PARTITION BY merchant_id, month
    ORDER BY transaction_date
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
  ) AS balance
FROM a;
```

---