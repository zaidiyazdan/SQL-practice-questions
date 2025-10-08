# SQL Notes

## Question
Given a table of SMS messages with sender, receiver, and number of messages sent, calculate the **total messages exchanged between each pair of people**, regardless of who sent the message.  

---

## Input Table: `subscriber`

| sms_date   | sender   | receiver | sms_no |
|------------|----------|----------|--------|
| 2020-04-01 | Avinash  | Vibhor   | 10     |
| 2020-04-01 | Vibhor   | Avinash  | 20     |
| 2020-04-01 | Avinash  | Pawan    | 30     |
| 2020-04-01 | Pawan    | Avinash  | 20     |
| 2020-04-01 | Vibhor   | Pawan    | 5      |
| 2020-04-01 | Pawan    | Vibhor   | 8      |
| 2020-04-01 | Vibhor   | Deepak   | 50     |

---

## Expected Output

| per1     | per2     | total_messages |
|----------|----------|----------------|
| Avinash  | Pawan    | 50             |
| Avinash  | Vibhor   | 30             |
| Deepak   | Vibhor   | 50             |
| Pawan    | Vibhor   | 13             |

---

## Steps / Explanation

1. **Identify unique pairs**:  
   - For counting messages between two people regardless of direction, we need to treat `(Avinash → Vibhor)` and `(Vibhor → Avinash)` as the same pair.

2. **Normalize pair order**:  
   - Use a `CASE` statement to always assign the lexicographically **larger name as `per1`** and the smaller as `per2`.  
   - This ensures `(A, B)` and `(B, A)` are treated as `(B, A)` consistently.

3. **Aggregate messages**:  
   - After normalizing pairs, **sum the `sms_no`** for each pair to get the total messages exchanged.

4. **Group by normalized pair**:  
   - Use `GROUP BY per1, per2` to calculate totals per pair.

---

## Query

```sql
WITH a AS (
  SELECT 
    sms_date,
    CASE WHEN sender > receiver THEN sender ELSE receiver END AS per1,
    CASE WHEN sender < receiver THEN sender ELSE receiver END AS per2,
    sms_no
  FROM subscriber
)
SELECT 
  per1,
  per2,
  SUM(sms_no) AS total_messages
FROM a
GROUP BY per1, per2;
