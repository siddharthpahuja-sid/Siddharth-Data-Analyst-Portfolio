
# SQL GROUP BY and HAVING

This section covers GROUP BY and HAVING clauses using MySQL.

## 1. GROUP BY with COUNT()

```sql
SELECT Department, COUNT(*) AS Total_Employees
FROM Employees
GROUP BY Department;
```

**Explanation:** Groups employees by department and counts the employees in each department.

**Expected Output:**
- HR – 1
- IT – 2
- Sales – 2

**Screenshot:** `group-by-count.png`

**Output:**

![GROUP BY COUNT](group-by-count.png)

## 2. GROUP BY with SUM()

```sql
SELECT Department, SUM(Salary) AS Total_Salary
FROM Employees
GROUP BY Department;
```

**Explanation:** Calculates the total salary for each department.

**Expected Output:**
- HR – 30000
- IT – 90000
- Sales – 80000

**Screenshot:** `group-by-sum.png`

**Output:**

![GROUP BY SUM](group-by-sum.png)

## 3. GROUP BY with AVG()

```sql
SELECT Department, AVG(Salary) AS Average_Salary
FROM Employees
GROUP BY Department;
```

**Explanation:** Calculates the average salary for each department.

**Expected Output:**
- HR – 30000
- IT – 45000
- Sales – 40000

**Screenshot:** `group-by-average.png`

**Output:**

![GROUP BY AVG](group-by-average.png)

## 4. HAVING Clause

```sql
SELECT Department, COUNT(*) AS Total_Employees
FROM Employees
GROUP BY Department
HAVING COUNT(*) > 1;
```

**Explanation:** Displays only departments having more than one employee.

**Expected Output:**
- IT – 2
- Sales – 2

**Screenshot:** `having-condition.png`

**Output:**

![HAVING Condition](having-condition.png)

## 5. GROUP BY with ORDER BY

```sql
SELECT Department, SUM(Salary) AS Total_Salary
FROM Employees
GROUP BY Department
ORDER BY Total_Salary DESC;
```

**Explanation:** Groups employees by department and sorts departments by total salary in descending order.

**Expected Output:**
- IT – 90000
- Sales – 80000
- HR – 30000

**Screenshot:** `group-by-order-by.png`

**Output:**

![GROUP BY ORDER BY](group-by-order-by.png)

---

## Skills Covered

- GROUP BY
- COUNT() with GROUP BY
- SUM() with GROUP BY
- AVG() with GROUP BY
- HAVING
- GROUP BY with ORDER BY
