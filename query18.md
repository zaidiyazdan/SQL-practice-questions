# 📝 SQL Notes

### Question  
Find the cities where the number of COVID cases is **monotonically increasing (or non-decreasing) over time**.

---

### Input Table: `covid`

| city      | days       | cases |
|-----------|------------|-------|
| DELHI     | 2022-01-01 | 100   |
| DELHI     | 2022-01-02 | 200   |
| DELHI     | 2022-01-03 | 300   |
| MUMBAI    | 2022-01-01 | 100   |
| MUMBAI    | 2022-01-02 | 100   |
| MUMBAI    | 2022-01-03 | 300   |
| CHENNAI   | 2022-01-01 | 100   |
| CHENNAI   | 2022-01-02 | 200   |
| CHENNAI   | 2022-01-03 | 150   |
| BANGALORE | 2022-01-01 | 100   |
| BANGALORE | 2022-01-02 | 300   |
| BANGALORE | 2022-01-03 | 200   |
| BANGALORE | 2022-01-04 | 400   |

---

### Output Table

| city   |
|--------|
| DELHI  |
| MUMBAI |

---

### Steps  

1. For each city:  
   - Assign a row number ordered by **cases** (`rk1`).  
   - Assign a row number ordered by **days** (`rk2`).  

2. If the cases are monotonically increasing with time, then the ordering by **cases** and the ordering by **days** will be the same.  
   - Meaning: `rk1 = rk2` for all rows of that city.  

3. Check mismatches by summing `(rk1 != rk2)`.  
   - If sum = 0 → city has strictly increasing (or non-decreasing) cases.  

---

### Query  

```sql
with a as (
  select city,
         row_number() over(partition by city order by cases) rk1,
         row_number() over(partition by city order by days) rk2
  from covid
)
select city
from a
group by city
having sum(case when rk1 != rk2 then 1 else 0 end) = 0;
