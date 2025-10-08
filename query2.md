## Question
Given a table `customer_orders` with orders data, for **each day** find:
- The count of **new customers** (customers whose first-ever order date is that day).
- The count of **old/repeat customers** (customers who have ordered before that day).

---

## Input Table: `customer_orders`

| order_id | customer_id | order_date  | order_amount |
|----------|-------------|-------------|--------------|
| 1        | 100         | 2022-01-01  | 2000         |
| 2        | 200         | 2022-01-01  | 2500         |
| 3        | 300         | 2022-01-01  | 2100         |
| 4        | 100         | 2022-01-02  | 2000         |
| 5        | 400         | 2022-01-02  | 2200         |
| 6        | 500         | 2022-01-02  | 2700         |
| 7        | 100         | 2022-01-03  | 3000         |
| 8        | 400         | 2022-01-03  | 1000         |
| 9        | 600         | 2022-01-03  | 3000         |

---

## Output Table (Answer)

| order_date  | new_customer_count | old_customer_count |
|-------------|--------------------|--------------------|
| 2022-01-01  | 3                  | 0                  |
| 2022-01-02  | 2                  | 1                  |
| 2022-01-03  | 1                  | 2                  |

---

## Steps (Solution — point by point)
1. **Find first order date per customer**: For every `customer_id`, compute the minimum `order_date` — this is the customer's first (new) order date.  
2. **Join back to orders**: Join this `min_order` result to the original `customer_orders` on `customer_id` so each order row knows the customer's first order date.  
3. **Classify each order**: For each order row, check if the `order_date` equals the customer's first order date:
   - If equal → that order corresponds to a **new customer** (for that date).
   - If not equal → it's an **old/repeat customer** (for that date).
4. **Aggregate by date**: Group by `order_date`. Count how many rows are new (`SUM(CASE WHEN ... THEN 1 END)`) and compute old as `total - new`.  
5. **Note on duplicates**: This approach counts rows (orders). If you want to count **distinct customers per day** (avoiding double-counting a customer who placed multiple orders on the same day), replace `COUNT(1)` with `COUNT(DISTINCT customer_id)` where appropriate.

---

## Query

```sql
WITH min_order AS (
    SELECT
        customer_id,
        MIN(order_date) AS order_date
    FROM customer_orders
    GROUP BY customer_id
)
SELECT
    o.order_date,
    SUM(CASE WHEN o.order_date = mo.order_date THEN 1 ELSE 0 END) AS new_customer_count,
    COUNT(1) - SUM(CASE WHEN o.order_date = mo.order_date THEN 1 ELSE 0 END) AS old_customer_count
FROM customer_orders o
INNER JOIN min_order mo
    ON mo.customer_id = o.customer_id
GROUP BY o.order_date
ORDER BY o.order_date;
