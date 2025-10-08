# 📝 SQL Notes

### Question  
For each customer, find the **maximum number of products they can buy within their budget**, prioritizing cheaper products first, and list which products they can afford.  

---

### Input Tables  

**products**

| product_id | cost |
|------------|------|
| P1         | 200  |
| P2         | 300  |
| P3         | 500  |
| P4         | 800  |

**customer_budget**

| customer_id | budget |
|-------------|--------|
| 100         | 400    |
| 200         | 800    |
| 300         | 1500   |

---

### Correct Output  

| customer_id | budget | products_count | product_list |
|-------------|--------|----------------|--------------|
| 100         | 400    | 1              | P1           |
| 200         | 800    | 2              | P1,P2        |
| 300         | 1500   | 3              | P1,P2,P3     |

---

### Explanation  

1. Compute a **running sum of product costs** in ascending order.  
   - Ensures customers buy cheaper products first.  

2. For each customer, select only products where **running sum ≤ budget**.  

3. Aggregate results per customer:  
   - `COUNT(*)` → number of products they can afford.  
   - `GROUP_CONCAT(product_id)` → list of products they can buy.  

4. Return results grouped by customer.

---

### Query

```sql

with a as (
  select product_id,
         sum(cost) over(order by cost rows between unbounded preceding and current row) as running_sum
  from products
)
select 
    c.customer_id,
    max(c.budget) as budget,
    count(*) as products_count,
    group_concat(a.product_id order by a.running_sum) as product_list
from customer_budget c
inner join a 
    on a.running_sum <= c.budget
group by c.customer_id;
