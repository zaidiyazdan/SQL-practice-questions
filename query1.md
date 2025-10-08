# Make a points table

## Question  
We have a table `icc_world_cup` storing cricket matches. Write a SQL query to calculate for each team:  
- Total matches played  
- Total wins  
- Total losses  

---

## Input Table: `icc_world_cup`

| Team_1 | Team_2 | Winner |
|--------|--------|--------|
| India  | SL     | India  |
| SL     | Aus    | Aus    |
| SA     | Eng    | Eng    |
| Eng    | NZ     | NZ     |
| Aus    | India  | India  |

---

## Output Table (Answer)

| Team  | total_matches | total_win | total_losses |
|-------|---------------|-----------|--------------|
| India | 2             | 2         | 0            |
| SL    | 2             | 0         | 2            |
| Aus   | 2             | 1         | 1            |
| SA    | 1             | 0         | 1            |
| Eng   | 2             | 1         | 1            |
| NZ    | 1             | 1         | 0            |

---

## Query  

```sql
WITH a AS (
    SELECT Team_1 AS team, 
           CASE WHEN Team_1 = Winner THEN 1 ELSE 0 END AS win_flag 
    FROM icc_world_cup
    UNION ALL
    SELECT Team_2 AS team, 
           CASE WHEN Team_2 = Winner THEN 1 ELSE 0 END AS win_flag 
    FROM icc_world_cup
)
SELECT team,
       COUNT(1) AS total_matches, 
       SUM(win_flag) AS total_win, 
       COUNT(1) - SUM(win_flag) AS total_losses
FROM a 
GROUP BY team;