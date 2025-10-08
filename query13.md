## Question  
Given two tables `orders` and `products`, find all **pairs of products ordered together**  count how many times each pair appears.

---

## Input Tables

### Table: `orders`

| order_id | customer_id | product_id |
|----------|-------------|------------|
| 1        | 1           | 1          |
| 1        | 1           | 2          |
| 1        | 1           | 3          |
| 2        | 2           | 1          |
| 2        | 2           | 2          |
| 2        | 2           | 4          |
| 3        | 1           | 5          |

### Table: `products`

| id | name |
|----|------|
| 1  | A    |
| 2  | B    |
| 3  | C    |
| 4  | D    |
| 5  | E    |

---

## Output Table (Answer)

| count | name | name |
|-------|------|------|
| 2     | A    | B    |
| 1     | A    | C    |
| 1     | B    | C    |
| 1     | A    | D    |
| 1     | B    | D    |

*Explanation:* Each row shows a **pair of products ordered together** (`name`, `name`) and the number of times (`count`) they appear together in any order.

### Solution 

* Taking Cross product of table with a self join on Order_id where each product_id pair is made (we used inner join where in result each id it mapped with all the rows of same id)

* One important trick used to remove duplicates form the self join table is , using < condition where only one of the who pair is kept

* Now it is easy just join with the another table to get names and group by on the pair and count how many time they appear

---

## Query

```sql
WITH all_orders AS (
    SELECT o.order_id, 
           o.product_id AS p1, 
           oi.product_id AS p2
    FROM orders o
    INNER JOIN orders oi 
        ON o.order_id = oi.order_id
    WHERE o.product_id < oi.product_id
)
SELECT COUNT(*) AS count, 
       p.name, 
       pp.name
FROM all_orders ao
INNER JOIN products p  ON ao.p1 = p.id
INNER JOIN products pp ON ao.p2 = pp.id
GROUP BY p.name, pp.name;
