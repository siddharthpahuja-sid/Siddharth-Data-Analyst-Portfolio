
# SQL Aggregate Functions

This section covers SQL aggregate functions using MySQL.

## 1. COUNT() Function

```sql
SELECT COUNT(*) AS Total_Employees
FROM Employees;
```

**Explanation:** Counts the total number of employees.

**Expected Output:** 5

**Output:**

![COUNT Function](count-employees.png)

## 2. SUM() Function

```sql
SELECT SUM(Salary) AS Total_Salary
FROM Employees;
```

**Explanation:** Calculates the total salary of all employees.

**Expected Output:** 200000

**Output:**

![SUM Function](sum-salary.png)

## 3. AVG() Function

```sql
SELECT AVG(Salary) AS Average_Salary
FROM Employees;
```

**Explanation:** Calculates the average salary of all employees.

**Expected Output:** 40000

**Output:**

![AVG Function](average-salary.png)

## 4. MIN() Function

```sql
SELECT MIN(Salary) AS Minimum_Salary
FROM Employees;
```

**Explanation:** Finds the lowest salary.

**Expected Output:** 30000

**Output:**

![MIN Function](minimum-salary.png)

## 5. MAX() Function

```sql
SELECT MAX(Salary) AS Maximum_Salary
FROM Employees;
```

**Explanation:** Finds the highest salary.

**Expected Output:** 50000

**Output:**

![MAX Function](maximum-salary.png)

---

## Skills Covered

- COUNT()
- SUM()
- AVG()
- MIN()
- MAX()
