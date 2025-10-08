# 📘 Advanced SQL Notes

## Question
We have a table `activity` that tracks app events (`app-installed` and `app-purchase`) with `user_id`, `event_date`, and `country`.  
Find the **number of users** who installed the app and then made a purchase **the very next day**.

---

## Sample Input (table `activity`)

| user_id | event_name    | event_date | country   |
|---------|---------------|------------|-----------|
| 1       | app-installed | 2022-01-01 | India     |
| 1       | app-purchase  | 2022-01-02 | India     |
| 2       | app-installed | 2022-01-01 | USA       |
| 3       | app-installed | 2022-01-01 | USA       |
| 3       | app-purchase  | 2022-01-03 | USA       |
| 4       | app-installed | 2022-01-03 | India     |
| 4       | app-purchase  | 2022-01-03 | India     |
| 5       | app-installed | 2022-01-03 | SL        |
| 5       | app-purchase  | 2022-01-03 | SL        |
| 6       | app-installed | 2022-01-04 | Pakistan  |
| 6       | app-purchase  | 2022-01-04 | Pakistan  |

---

## Expected Output

| successful_users |
|------------------|
| 1                |

---

## Explanation
- We are asked to find users who **installed the app** and made a **purchase the very next day**.  
- Breakdown:
  - **User 1** → Installed on `2022-01-01`, purchased on `2022-01-02` → ✅ (valid).  
  - **User 2** → Installed on `2022-01-01`, but no purchase → ❌.  
  - **User 3** → Installed on `2022-01-01`, purchased on `2022-01-03` (2 days later) → ❌.  
  - **User 4, 5, 6** → Purchased on the **same day as install** → ❌ (not next day).  
- Only **User 1 qualifies**.  

---

## Steps (point by point)
1. Self-join the `activity` table on `user_id`.  
2. In the join condition:
   - `a.event_name = 'app-installed'`
   - `b.event_name = 'app-purchase'`
   - `DATEDIFF(b.event_date, a.event_date) = 1` (purchase exactly 1 day after install).  
3. Count distinct `user_id` to avoid duplicates.  

---

## Query

```sql
SELECT COUNT(DISTINCT a.user_id) AS successful_users
FROM activity a
INNER JOIN activity b 
  ON a.user_id = b.user_id
 AND a.event_name = 'app-installed'
 AND b.event_name = 'app-purchase'
 AND DATEDIFF(b.event_date, a.event_date) = 1;


-- Another approach using the window function lag() in which we basially takes the previous date and event for each user_id
 
with cte as (
    select
        user_id,
        event_name,
        event_date,
        lag(event_name) over(partition by user_id order by event_date) as prev_event,
        lag(event_date) over(partition by user_id order by event_date) as prev_date
    from activity
)
select count(distinct user_id) as users_converted_next_day
from cte
where event_name = 'app-purchase'
  and prev_event = 'app-installed'
  and datediff(event_date, prev_date) = 1;
