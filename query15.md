# 📘 Advanced SQL Notes

## Question
From a `UserActivity` table containing user activities with start and end dates,  
find each user’s **second most recent activity period** (based on `endDate`).  
If a user has only **one activity**, return that one.

---

## Sample Input (table `UserActivity`)

| username | activity | startDate   | endDate     |
|----------|----------|-------------|-------------|
| Alice    | Travel   | 2020-02-12  | 2020-02-20  |
| Alice    | Dancing  | 2020-02-21  | 2020-02-23  |
| Alice    | Travel   | 2020-02-24  | 2020-02-28  |
| Bob      | Travel   | 2020-02-11  | 2020-02-18  |

---

## Expected Output

| username | startDate   | endDate     |How do you find the longest consecutive sequence of values in a column?
|----------|-------------|-------------|
| Alice    | 2020-02-21  | 2020-02-23  |
| Bob      | 2020-02-11  | 2020-02-18  |

---

## Explanation
- **Alice** has 3 activities. Ordered by `endDate DESC`:  
  - Most recent → 2020-02-28  
  - **Second most recent → 2020-02-23** ✅  
  - Oldest → 2020-02-20  
- **Bob** has only one activity, so return that.  

---

## Steps (point by point)
1. Count activities per user (`cnt` CTE).  
2. Assign a row number per user ordered by `endDate DESC`.  
3. For users with multiple activities, return only the row where `rn = 2`.  
4. For users with only one activity, return that single row (`rn = 1`).  

---

## Query

```sql
WITH cnt AS (
  SELECT username, COUNT(*) AS activity_count
  FROM UserActivity
  GROUP BY username
),
b AS (
  SELECT 
    u.username, 
    u.startDate, 
    u.endDate, 
    cnt.activity_count,
    ROW_NUMBER() OVER(PARTITION BY u.username ORDER BY u.endDate DESC) AS rn
  FROM UserActivity u 
  INNER JOIN cnt ON u.username = cnt.username
)
SELECT username, startDate, endDate
FROM b
WHERE (activity_count = 1 AND rn = 1)  -- if only one activity
   OR (activity_count > 1 AND rn = 2); -- pick second most recent
