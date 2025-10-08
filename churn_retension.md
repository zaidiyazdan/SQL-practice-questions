# 📘 Advanced SQL Notes

## Question
Given a `transactions` table with `order_date`, compute **monthly retention and churn**.  
For each month, find:
- `retained_customers` = number of customers who had activity in the previous month and also in the current month (consecutive month retention),
- `churn_customers` = customers in the current month who were **not** retained (i.e., new or returned after a gap),
- `total_customers` = total distinct customers in that month.  
(Use a robust month-over-month comparison that works across years.)

---

## Sample Input (table `transactions`)

| order_id | cust_id | order_date  | amount |
|----------|---------|-------------|--------|
| 1        | 1       | 2020-01-15  | 150    |
| 2        | 1       | 2020-02-10  | 150    |
| 3        | 2       | 2020-01-16  | 150    |
| 4        | 2       | 2020-02-25  | 150    |
| 5        | 3       | 2020-01-10  | 150    |
| 6        | 3       | 2020-02-20  | 150    |
| 7        | 4       | 2020-01-20  | 150    |
| 8        | 5       | 2020-02-20  | 150    |

---

## Expected Output

| mnth    | retained_customers | churn_customers | total_customers | retention_rate |
|---------|--------------------:|----------------:|----------------:|---------------:|
| 2020-01 |                   0 |               4 |               4 |           0.00 |
| 2020-02 |                   3 |               1 |               4 |           0.75 |

**Notes on the numbers**
- Jan-2020 customers = {1,2,3,4} → none have a prior month → `retained_customers = 0`, `churn_customers = 4`.
- Feb-2020 customers = {1,2,3,5} → {1,2,3} were present in Jan → `retained_customers = 3`, `churn_customers = 1` (cust 5 is new).

---

## Explanation (easy, human-like)
1. First, we convert each `order_date` into a canonical month (e.g., `2020-02-01`) and deduplicate so that each customer-month appears only once. This ensures customers who order multiple times in a month are counted once.  
2. For each customer, we look at their previous active month using a window function (`LAG`) ordered by month.  
3. If the previous month is exactly one calendar month before the current month (handled via `TIMESTAMPDIFF(MONTH, prev_month, curr_month) = 1`), that customer is considered **retained** for this month.  
4. Finally, for each month we aggregate:
   - `retained_customers` = sum of retention flags,
   - `total_customers` = number of distinct customers that month,
   - `churn_customers` = `total_customers - retained_customers`.  
5. We also compute a `retention_rate` as `retained / total` (rounded to 2 decimals).  
6. Using `TIMESTAMPDIFF(MONTH, ...)` makes the logic robust across years (e.g., Dec → Jan).

**Important:** This metric measures **month-over-month retention among active customers**. `churn_customers` here refers to customers active in the current month who were **not** active in the immediately preceding month (i.e., they are new or returned after a gap), not customers lost from the previous month.

---

## Steps (point by point)
1. Build `cust_months` — one row per `cust_id` per month (deduplicated).  
2. Use `LAG(month_start)` partitioned by `cust_id` to get `prev_month_start`.  
3. Flag a row as retained if `prev_month_start` exists and the month difference is 1.  
4. Group by month and compute `SUM(retention_flag)`, `COUNT(1)`, and churn as `COUNT(1) - SUM(...)`.  
5. Order the results by month.

---

## Query (improved — handles year boundaries and duplicates; requires MySQL 8+ for window functions)

```sql
WITH cust_months AS (
  -- one row per customer per month (canonical month_start)
  SELECT
    cust_id,
    DATE_FORMAT(order_date, '%Y-%m-01') AS month_start
  FROM transactions
  GROUP BY cust_id, DATE_FORMAT(order_date, '%Y-%m-01')
),
flagged AS (
  -- get previous active month per customer
  SELECT
    cust_id,
    month_start,
    LAG(month_start) OVER (PARTITION BY cust_id ORDER BY month_start) AS prev_month_start
  FROM cust_months
),
retention AS (
  -- retention_flag = 1 when previous month is exactly 1 month before current
  SELECT
    cust_id,
    month_start,
    CASE
      WHEN prev_month_start IS NULL THEN 0
      WHEN TIMESTAMPDIFF(MONTH, prev_month_start, month_start) = 1 THEN 1
      ELSE 0
    END AS retention_flag
  FROM flagged
)
SELECT
  DATE_FORMAT(month_start, '%Y-%m') AS mnth,
  SUM(retention_flag) AS retained_customers,
  COUNT(1) - SUM(retention_flag) AS churn_customers,
  COUNT(1) AS total_customers,
  ROUND(SUM(retention_flag) * 1.0 / NULLIF(COUNT(1),0), 2) AS retention_rate
FROM retention
GROUP BY month_start
ORDER BY month_start;
 