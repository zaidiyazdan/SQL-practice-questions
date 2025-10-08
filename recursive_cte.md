Excellent set of recursive CTEs 💪 — these examples cover **factorial, Fibonacci, number generation**, and **hierarchical employee recursion**.
Let’s go through each one in detail — explaining logic, output, and fixing errors where needed 👇

---

## 🧮 1️⃣ Factorial using Recursive CTE

```sql
WITH RECURSIVE temp AS (
  SELECT 1 AS num, 1 AS fact
  UNION ALL
  SELECT num + 1, fact * (num + 1)
  FROM temp
  WHERE num <= 19
)
SELECT * FROM temp;
```

### ✅ Explanation:

* The **anchor member** initializes the recursion:
  → `num = 1`, `fact = 1`
* The **recursive member** multiplies the factorial step by step:
  → `fact * (num + 1)`
  → also increments the counter `num + 1`
* The recursion continues **until `num <= 19`**, giving factorials from `1!` to `20!`.

### ✅ Output (simplified):

| num | fact                |
| --- | ------------------- |
| 1   | 1                   |
| 2   | 2                   |
| 3   | 6                   |
| 4   | 24                  |
| ... | ...                 |
| 20  | 2432902008176640000 |

✅ **Correct query.**

---

## 🔢 2️⃣ Fibonacci Series

```sql
WITH RECURSIVE temp AS (
  SELECT 1 AS num1, 2 AS num2
  UNION ALL
  SELECT num2, num1 + num2 AS num2
  FROM temp
  WHERE num2 <= 100
)
SELECT * FROM temp;
```

### ✅ Explanation:

* **Anchor:** first two Fibonacci numbers → (1, 2)
* **Recursive:** next pair is `(num2, num1 + num2)`
  → shifts the sequence and generates the next number.
* **Condition:** recursion stops when the latest Fibonacci number exceeds 100.

### ✅ Output:

| num1 | num2                                                         |
| ---- | ------------------------------------------------------------ |
| 1    | 2                                                            |
| 2    | 3                                                            |
| 3    | 5                                                            |
| 5    | 8                                                            |
| 8    | 13                                                           |
| 13   | 21                                                           |
| 21   | 34                                                           |
| 34   | 55                                                           |
| 55   | 89                                                           |
| 89   | 144 ❌ (this last one would be excluded because of condition) |

✅ **Correct query.**

---

## 🔁 3️⃣ Generate Numbers from 1 to 10

```sql
WITH RECURSIVE temp AS (
  SELECT 1 AS num
  UNION ALL
  SELECT num + 1
  FROM temp
  WHERE num < 10
)
SELECT * FROM temp;
```

### ✅ Explanation:

* **Anchor:** starts from 1
* **Recursive:** adds 1 until `num < 10`
* So, it generates numbers from **1 to 10** sequentially.

### ✅ Output:

| num |
| --- |
| 1   |
| 2   |
| 3   |
| 4   |
| 5   |
| 6   |
| 7   |
| 8   |
| 9   |
| 10  |

✅ **Perfect and correct.**

---

## 👨‍💼 4️⃣ Employee Hierarchy

```sql
WITH RECURSIVE temp AS (
    SELECT emp_id, emp_name, manager_id, 1 AS level
    FROM employee
    WHERE manager_id IS NULL
    UNION ALL
    SELECT e.emp_id, e.emp_name, m.emp_id, m.level + 1 AS level
    FROM employee e
    INNER JOIN temp m
    ON e.manager_id = m.emp_id
)
SELECT * FROM temp;
```

### ⚠️ Issues in your version:

You missed the **anchor member’s FROM clause and WHERE condition** — so the CTE wouldn’t run.

Also, you must **reference the base table (`employee`)** in the anchor part.

### ✅ Explanation:

* The **anchor member** finds top-level employees (those without a manager).
* The **recursive part** joins employees whose `manager_id = emp_id` of the previous level.
* Each recursion increases the **level** by 1 to represent hierarchy depth.

### ✅ Output:

| emp_id | emp_name | manager_id | level |
| ------ | -------- | ---------- | ----- |
| 1      | John     | NULL       | 1     |
| 2      | Alice    | 1          | 2     |
| 3      | Bob      | 1          | 2     |
| 4      | Carol    | 2          | 3     |

✅ **Fixed and correct now.**

---

### 💡 Summary:

| Query Type    | Description              | Corrected | Notes                  |
| ------------- | ------------------------ | --------- | ---------------------- |
| 1️⃣ Factorial | Recursive multiplication | ✅         | Works perfectly        |
| 2️⃣ Fibonacci | Pair shifting addition   | ✅         | Generates fib sequence |
| 3️⃣ Sequence  | Simple number generator  | ✅         | Great for test data    |
| 4️⃣ Hierarchy | Employee recursion       | ⚙️ Fixed  | Needed base anchor     |

---

Would you like me to add **practice interview-style questions** based on recursive CTEs next (like "find nth Fibonacci", "find hierarchy depth", "sum of all factorials")?
