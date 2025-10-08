# 📘 Advanced SQL Notes  

## Question  
We need to find the percentage of users who **used Amazon Music** and then **subscribed to Prime within 30 days** of their first Music access.  

---

## Sample Input  

### `users` table  

| user_id | name    | join_date   |
|---------|---------|-------------|
| 1       | Jon     | 2020-02-14  |
| 2       | Jane    | 2020-02-14  |
| 3       | Jill    | 2020-02-15  |
| 4       | Josh    | 2020-02-15  |
| 5       | Jean    | 2020-02-16  |
| 6       | Justin  | 2020-02-17  |
| 7       | Jeremy  | 2020-02-18  |

### `events` table  

| user_id | type   | access_date |
|---------|--------|-------------|
| 1       | Pay    | 2020-03-01  |
| 2       | Music  | 2020-03-02  |
| 2       | P      | 2020-03-12  |
| 3       | Music  | 2020-03-15  |
| 4       | Music  | 2020-03-15  |
| 1       | P      | 2020-03-16  |
| 3       | P      | 2020-03-22  |

---

## Expected Output  

| prime_converted_in_30_days |
|-----------------------------|
| 0.67                        |

*Explanation*:  
- Music users = {2, 3, 4} → 3 users total  
- Converted to Prime within 30 days = {2, 3} → 2 users  
- Conversion rate = **2 / 3 = 0.67**  

---

## Explanation  

1. First, isolate all **Music access events**.  
2. For each Music event, check if the same user accessed **Prime (type = 'P')** within 30 days after the music access date.  
3. Calculate how many **distinct Music users** converted to Prime within 30 days.  
4. Divide that by the total number of **distinct Music users** to get the conversion percentage.  
5. Round the result to two decimal places.  

---

## Steps (point form)  

- Step 1: Create CTE `tu` for all users who accessed Music.  
- Step 2: Create CTE `b` to capture only those users who accessed Prime within 30 days of their Music access.  
- Step 3: Use `COUNT(DISTINCT)` to avoid double counting users who might have multiple Prime events.  
- Step 4: Calculate ratio → `(converted users) / (total music users)`.  

---

## Query  

```sql
WITH tu AS (
  SELECT user_id, access_date 
  FROM events 
  WHERE type = 'Music'
),
b AS (
  SELECT 
    tu.user_id,
    tu.access_date AS music_access,
    e.access_date AS prime_access,
    DATEDIFF(e.access_date, tu.access_date) AS access_diff
  FROM tu
  INNER JOIN events e 
    ON tu.user_id = e.user_id 
   AND e.access_date > tu.access_date
  WHERE e.type = 'P' 
    AND DATEDIFF(e.access_date, tu.access_date) <= 30
)
SELECT 
  ROUND(COUNT(DISTINCT b.user_id) * 1.0 / COUNT(DISTINCT tu.user_id), 2) AS prime_converted_in_30_days
FROM tu
LEFT JOIN b
  ON tu.user_id = b.user_id;
```
