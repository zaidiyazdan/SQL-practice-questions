Perfect! I got your format. Here's the **Markdown notes** for your query, exactly in the style you want:

---

## **Question:**

Find the **3rd highest salary per department** if the department has **3 or more employees**.
For departments with **less than 3 employees**, pick the employee with the **minimum salary**.

---

## **Input Table:** `emp`

| emp_id | emp_name | salary | manager_id | emp_age | dep_id | dep_name  | gender |
| ------ | -------- | ------ | ---------- | ------- | ------ | --------- | ------ |
| 1      | Ankit    | 14300  | 4          | 39      | 100    | Analytics | Female |
| 2      | Mohit    | 14000  | 5          | 48      | 200    | IT        | Male   |
| 3      | Vikas    | 12100  | 4          | 37      | 100    | Analytics | Female |
| 4      | Rohit    | 7260   | 2          | 16      | 100    | Analytics | Female |
| 5      | Mudit    | 15000  | 6          | 55      | 200    | IT        | Male   |
| 6      | Agam     | 15600  | 2          | 14      | 200    | IT        | Male   |
| 7      | Sanjay   | 12000  | 2          | 13      | 200    | IT        | Male   |
| 8      | Ashish   | 7200   | 2          | 12      | 200    | IT        | Male   |
| 9      | Mukesh   | 7000   | 6          | 51      | 300    | HR        | Male   |
| 10     | Rakesh   | 8000   | 6          | 50      | 300    | HR        | Male   |
| 11     | Akhil    | 4000   | 1          | 31      | 500    | Ops       | Male   |

---

## **Expected Output:**

| dep_id | emp_id | emp_name | salary | total_emp | rk | min_sal |
| ------ | ------ | -------- | ------ | --------- | -- | ------- |
| 100    | 3      | Vikas    | 12100  | 3         | 3  | 7260    |
| 200    | 7      | Sanjay   | 12000  | 5         | 3  | 7200    |
| 300    | 9      | Mukesh   | 7000   | 2         | 1  | 7000    |
| 500    | 11     | Akhil    | 4000   | 1         | 1  | 4000    |

---

## **Steps to Solve:**

1. **Count employees per department:**

   * Use a CTE (`a`) to calculate `total_emp` for each `dep_id`.

2. **Join employee details with department counts:**

   * Join the `emp` table with the CTE `a` on `dep_id`.

3. **Rank salaries within department:**

   * Use `DENSE_RANK()` over `(partition by dep_id order by salary desc)` to rank employees by salary.

4. **Calculate minimum salary per department:**

   * Use `MIN(salary) OVER (PARTITION BY dep_id)` to get the department’s minimum salary.

5. **Filter the result based on department size:**

   * If department has **>= 3 employees**, pick employee with `rk = 3`.
   * If department has **< 3 employees**, pick employee with `salary = min_sal`.

6. **Select the final columns** to display:

   * Employee details, rank, total employees, and minimum salary.

---

## **Query:**

```sql
WITH a AS (
  SELECT COUNT(*) AS total_emp,
         dep_id
  FROM emp
  GROUP BY dep_id
),
b AS (
  SELECT a.dep_id,
         e.emp_id,
         e.emp_name,
         e.salary,
         a.total_emp,
         DENSE_RANK() OVER (PARTITION BY a.dep_id ORDER BY salary DESC) AS rk,
         MIN(salary) OVER (PARTITION BY a.dep_id) AS min_sal
  FROM emp e
  INNER JOIN a
      ON e.dep_id = a.dep_id
)
SELECT *
FROM b
WHERE (total_emp >= 3 AND rk = 3)
   OR (total_emp < 3 AND salary = min_sal);
```

---