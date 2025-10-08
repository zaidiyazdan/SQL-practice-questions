# 📘 Advanced SQL Notes

## Question
We have a table `spending` that logs user purchases on an e-commerce site.  
Each row records:
- `user_id`
- `spend_date`
- `platform` (either `mobile` or `desktop`)
- `amount`

We need to find, for each date:
1. Total number of users  
2. Total amount spent  
Separated into **mobile only**, **desktop only**, and **both mobile + desktop together**.

---

## Sample Input Table: `spending`

| user_id | spend_date | platform | amount |
|---------|------------|----------|--------|
| 1       | 2019-07-01 | mobile   | 100    |
| 1       | 2019-07-01 | desktop  | 100    |
| 2       | 2019-07-01 | mobile   | 100    |
| 2       | 2019-07-02 | mobile   | 100    |
| 3       | 2019-07-01 | desktop  | 100    |
| 3       | 2019-07-02 | desktop  | 100    |

---

## Expected Output Table

| spend_date | plat     | total_amount | total_users |
|------------|----------|--------------|-------------|
| 2019-07-01 | both     | 200          | 1           |
| 2019-07-01 | mobile   | 100          | 1           |
| 2019-07-01 | desktop  | 100          | 1           |
| 2019-07-02 | mobile   | 100          | 1           |
| 2019-07-02 | desktop  | 100          | 1           |

---

## Explanation (Easy & Human-like)
1. First, we need to check if a user used **one platform or both** on the same date.  
   - Example: On `2019-07-01`, user `1` used **both mobile and desktop**, so they belong to the **both** category.  
   - User `2` only used **mobile** on that date.  
   - User `3` only used **desktop** on that date.  

2. To do this, we group by `spend_date` and `user_id` and count **distinct platforms**.  
   - If the count is `1`, the platform stays as is (`mobile` or `desktop`).  
   - If the count is `> 1`, we classify it as **both**.  

3. Once classified, we group again by `spend_date` and platform category to calculate:  
   - `SUM(amount)` → total spending  
   - `COUNT(DISTINCT user_id)` → number of unique users  

4. Finally, we order by `spend_date` to get results in date order.  

---

## Steps (Point by Point)
1. Create a **CTE (`user_platforms`)** that finds how many platforms each user used per date (`COUNT(DISTINCT platform)`).  
2. Create another **CTE (`classified`)** to mark users as `mobile`, `desktop`, or `both`.  
3. Aggregate by `spend_date` and `plat`:
   - `SUM(amount)` for total spend.  
   - `COUNT(DISTINCT user_id)` for total users.  

---

## Query

```sql
WITH user_platforms AS (
    SELECT 
        spend_date,
        user_id,
        COUNT(DISTINCT platform) AS platform_count
    FROM spending
    GROUP BY spend_date, user_id
),
classified AS (
    SELECT 
        s.spend_date,
        s.user_id,
        s.amount,
        CASE 
            WHEN up.platform_count > 1 THEN 'both'
            ELSE s.platform
        END AS plat
    FROM spending s
    JOIN user_platforms up
      ON s.spend_date = up.spend_date 
     AND s.user_id = up.user_id
)
SELECT
    spend_date,
    plat,
    SUM(amount) AS total_amount,
    COUNT(DISTINCT user_id) AS total_users
FROM classified
GROUP BY spend_date, plat
ORDER BY spend_date;
