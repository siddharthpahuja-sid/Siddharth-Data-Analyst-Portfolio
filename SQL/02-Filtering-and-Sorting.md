
# SQL Filtering and Sorting

This section covers SQL filtering and sorting techniques using MySQL.

## 1. WHERE Condition

```sql
SELECT * FROM Employees
WHERE Salary > 40000;
```

**Explanation:** Filters employees whose salary is greater than 40000.

**Output:**

![WHERE Salary Greater Than](where-salary-greater-than.png)

## 2. AND Operator

```sql
SELECT * FROM Employees
WHERE Department = 'IT' AND Salary > 40000;
```

**Explanation:** Returns employees who belong to the IT department AND have a salary greater than 40000.

**Output:**

![AND Operator](and-condition.png)

## 3. OR Operator

```sql
SELECT * FROM Employees
WHERE Department = 'HR' OR Department = 'Sales';
```

**Explanation:** Returns employees who belong to either HR or Sales department.

**Output:**

![OR Operator](or-condition.png)

## 4. IN Operator

```sql
SELECT * FROM Employees
WHERE Department IN ('IT', 'HR');
```

**Explanation:** Filters employees belonging to IT or HR departments.

**Output:**

![IN Operator](in-condition.png)

## 5. BETWEEN Operator

```sql
SELECT * FROM Employees
WHERE Salary BETWEEN 30000 AND 45000;
```

**Explanation:** Returns employees whose salary is between 30000 and 45000, including both values.

**Output:**

![BETWEEN Operator](between-condition.png)

## 6. LIKE Operator

```sql
SELECT * FROM Employees
WHERE EmployeeName LIKE 'A%';
```

**Explanation:** Finds employees whose names start with the letter A.

**Output:**

![LIKE Operator](like-condition.png)

## 7. ORDER BY Ascending

```sql
SELECT * FROM Employees
ORDER BY Salary ASC;
```

**Explanation:** Sorts employees by salary from lowest to highest.

**Output:**

![ORDER BY Ascending](order-by-ascending.png)

## 8. ORDER BY Descending

```sql
SELECT * FROM Employees
ORDER BY Salary DESC;
```

**Explanation:** Sorts employees by salary from highest to lowest.

**Output:**

![ORDER BY Descending](order-by-descending.png)

## 9. LIMIT Operator

```sql
SELECT * FROM Employees
LIMIT 3;
```

**Explanation:** Displays only the first 3 records.

**Output:**

![LIMIT Operator](limit-records.png)

---

## Skills Covered

- WHERE
- AND and OR
- IN
- BETWEEN
- LIKE
- ORDER BY
- LIMIT
