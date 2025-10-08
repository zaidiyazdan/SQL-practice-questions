# 📘 Advanced SQL Notes

## Question
We have a table `time_slots` that contains users' booked time intervals (`start_time`, `end_time`).  
We want to **merge overlapping intervals per user** to get the consolidated time ranges.

---

## Sample Input Table: `time_slots`

| user_id | start_time          | end_time            |
|---------|---------------------|---------------------|
| 1       | 2023-10-01 09:00:00 | 2023-10-01 11:00:00 |
| 1       | 2023-10-01 10:30:00 | 2023-10-01 12:00:00 |
| 1       | 2023-10-01 13:00:00 | 2023-10-01 14:00:00 |
| 2       | 2023-10-01 09:00:00 | 2023-10-01 10:00:00 |
| 2       | 2023-10-01 09:30:00 | 2023-10-01 11:00:00 |

---

## Expected Output Table

| user_id | start_time          | end_time            |
|---------|---------------------|---------------------|
| 1       | 2023-10-01 09:00:00 | 2023-10-01 12:00:00 |
| 1       | 2023-10-01 13:00:00 | 2023-10-01 14:00:00 |
| 2       | 2023-10-01 09:00:00 | 2023-10-01 11:00:00 |

---

## Explanation
- For each user, we check if a time slot overlaps with the previous one.  
- If `prev_end > start_time`, it means there is overlap → do not start a new group.  
- If `prev_end <= start_time`, it means no overlap → start a new group.  
- Use a running sum of the "new group flag" to assign a **group key** for overlapping intervals.  
- Finally, group by `user_id` and `group_key` to get the **min start_time** and **max end_time** of each merged interval.  

---

## Steps (point by point)
1. Use `LAG(end_time)` window function to get the previous interval’s end time per user.  
2. Flag whether the current interval starts a **new group** (no overlap) or not.  
3. Use `SUM(flag)` as a running total to assign a **group key** for overlapping intervals.  
4. Group by `user_id` and `group_key` to merge intervals (`MIN(start_time)` and `MAX(end_time)`).  

---

## Query

```sql
WITH a AS (
    SELECT 
        user_id,
        start_time,
        end_time,
        LAG(end_time,1) OVER(PARTITION BY user_id ORDER BY start_time) AS prev_end
    FROM time_slots
),
b AS (
    SELECT 
        user_id,
        start_time,
        end_time,
        CASE WHEN prev_end > start_time THEN 0 ELSE 1 END AS flag
    FROM a
),
c AS (
    SELECT 
        user_id,
        start_time,
        end_time,
        SUM(flag) OVER(PARTITION BY user_id ORDER BY start_time ROWS UNBOUNDED PRECEDING) AS group_key
    FROM b
)
SELECT 
    user_id,
    MIN(start_time) AS start_time,
    MAX(end_time) AS end_time
FROM c
GROUP BY user_id, group_key;
