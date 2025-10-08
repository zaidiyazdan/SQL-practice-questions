# 📝 SQL Notes

### Question  
Find companies that have **at least 2 users who can speak both English and German**.

---

### Input Table: `company_users`

| company_id | user_id | language |
|------------|---------|----------|
| 1          | 1       | English  |
| 1          | 1       | German   |
| 1          | 2       | English  |
| 1          | 3       | German   |
| 1          | 3       | English  |
| 1          | 4       | English  |
| 2          | 5       | English  |
| 2          | 5       | German   |
| 2          | 5       | Spanish  |
| 2          | 6       | German   |
| 2          | 6       | Spanish  |
| 2          | 7       | English  |

---

### Expected Output  

| company_id |
|------------|
| 1          |

---

### Explanation  

1. First, we need to find **users who speak both English and German**.  
   - We filter rows where `language IN ('English', 'German')`.  
   - Then `GROUP BY company_id, user_id`.  
   - Only keep those users where `COUNT(DISTINCT language) = 2`.  

2. Once we have such bilingual users, we group them by `company_id`.  

3. Keep only companies where the **number of distinct users ≥ 2**.  

---

### Steps  

1. **Filter users** who know English or German.  
2. **Group by company & user** to check if both languages are present.  
3. Keep only those users with `count(distinct language) = 2`.  
4. **Group by company** and count distinct users.  
5. Keep companies having at least 2 such bilingual users.  

---

### Query  

```sql
with a as (
  select company_id, user_id
  from company_users
  where language in ('English', 'German')
  group by company_id, user_id
  having count(distinct language) = 2
)
select company_id
from a
group by company_id
having count(distinct user_id) >= 2;
