# 📘 Advanced SQL Notes

## Question
Given a table `entries` with columns: `name`, `address`, `email`, `floor`, `resources`, write a SQL query to find for **each person**:
- Total number of visits (total rows for that person).
- The floor they visited most frequently (`most_visited_floor`).
- The number of times they visited that floor (`times_visited`).
- All resources used by that person (concatenated as comma-separated string).

---

## Input Table: `entries`

| name | address   | email        | floor | resources |
|------|-----------|--------------|-------|-----------|
| A    | Bangalore | A@gmail.com  | 1     | CPU       |
| A    | Bangalore | A1@gmail.com | 1     | CPU       |
| A    | Bangalore | A2@gmail.com | 2     | DESKTOP   |
| B    | Bangalore | B@gmail.com  | 2     | DESKTOP   |
| B    | Bangalore | B1@gmail.com | 2     | DESKTOP   |
| B    | Bangalore | B2@gmail.com | 1     | MONITOR   |

---

## Output Table (Answer)

| name | total_visits | most_visited_floor | times_visited | resources              |
|------|--------------|------------------|---------------|-----------------------|
| A    | 3            | 1                | 2             | CPU,CPU,DESKTOP       |
| B    | 3            | 2                | 2             | DESKTOP,DESKTOP,MONITOR|

---

## Steps (Solution — point by point)

1. **Count visits per floor per person**:  
   - Use `COUNT(*)` grouped by `name` and `floor` to determine how many times each person visited each floor.  
   - This aggregated value (`COUNT(*)`) is then used **inside the `ROW_NUMBER()` window function** to rank floors by visit frequency.  
   - **Note:** You can use an aggregated value like `COUNT(*)` inside a `ROW_NUMBER() OVER (...)` or other window functions as shown.  

2. **Rank floors per person**:  
   - `ROW_NUMBER() OVER (PARTITION BY name ORDER BY COUNT(*) DESC)` assigns a rank to each floor per person based on number of visits.  
   - `rn = 1` identifies the **most visited floor**.

3. **Aggregate final results**:  
   - Join back to the original `entries` table on `name` and `floor` to collect all resources for that person.  
   - `SUM(1)` counts total visits for each person.  

4. **Concatenate resources using `STRING_AGG`**:  
   - `STRING_AGG(e.resources, ',')` creates a **comma-separated string of all resources** used by a person.  
   - **Note:** `STRING_AGG` is an aggregate function that combines multiple string values from rows into a single string with a specified delimiter.  
   - This is very useful for summarizing categorical or textual data.

5. **Filter for most visited floor**:  
   - Only keep rows where `rn = 1` to get the floor with maximum visits per person.  

6. **Group by name, floor, and times_visited**:  
   - Ensures correct aggregation of resources and counts.

---

## Query

```sql
WITH ranked AS (
    SELECT 
        name,
        floor,
        COUNT(*) AS times_visited,
        ROW_NUMBER() OVER (PARTITION BY name ORDER BY COUNT(*) DESC) AS rn
    FROM entries
    GROUP BY name, floor
),
final AS (
    SELECT 
        e.name,
        SUM(1) AS total_visits,
        r.floor AS most_visited_floor,
        r.times_visited,
        STRING_AGG(e.resources, ',') AS resources
    FROM entries e
    JOIN ranked r 
      ON e.name = r.name AND e.floor = r.floor
    WHERE r.rn = 1
    GROUP BY e.name, r.floor, r.times_visited
)
SELECT *
FROM final;
