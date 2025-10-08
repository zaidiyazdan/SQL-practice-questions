# 📘 Advanced SQL Notes

## Question
Given a table `dates` with a single column `input_date`, write a SQL query to find the **next `n`-th Sunday** after the given date.  
- Here, `n = 3`.  
- That is, compute the 3rd Sunday after the given `input_date`.

---

## Input Table: `dates`

| input_date |
|------------|
| 2023-03-02 |

---

## Output Table (Answer)

| third_sunday |
|--------------|
| 2023-03-19   |

*Explanation:* Starting from `2023-03-02` (Thursday), the 3rd Sunday after that date is `'2023-03-19'`.

---

## Steps (Solution — point by point)
1. **Understand day numbering with `DAYOFWEEK()`**:  
   - `DAYOFWEEK(date)` returns an integer `1-7` where `1 = Sunday`, `2 = Monday`, … `7 = Saturday`.

2. **Calculate days to first upcoming Sunday**:  
   - `8 - DAYOFWEEK(input_date)` gives the number of days from the given date to the **first upcoming Sunday**.

3. **Compute `n`-th Sunday**:  
   - For the `n`-th Sunday, we add `(7 * (n - 1))` days to the first Sunday.  
   - Formula: `days_to_add = 8 - DAYOFWEEK(input_date) + 7 * (n - 1)`

4. **Use `DATE_ADD()` to add days**:  
   - Syntax: `DATE_ADD(date, INTERVAL <number> DAY)`  
   - Example: `DATE_ADD(input_date, INTERVAL days_to_add DAY)` gives the `n`-th upcoming Sunday.

---

## Query

```sql
SELECT 
    DATE_ADD(input_date, INTERVAL (8 - DAYOFWEEK(input_date) + 7 * (3 - 1)) DAY) AS third_sunday
FROM dates;
