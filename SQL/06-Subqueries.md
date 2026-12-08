
# SQL Subqueries

This section covers SQL subqueries using MySQL.

A subquery is a query written inside another SQL query. It helps retrieve data based on the result of another query.

## 1. Employees Earning More Than Average Salary

```sql
SELECT *
FROM Employees
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employees
);
```

**Explanation:** Finds employees whose salary is greater than the average salary.

![Employees Above Average Salary](employees-above-average-salary.png)

## 2. Employees Working in Departments with More Than One Employee

```sql
SELECT *
FROM Employees
WHERE DepartmentID IN (
    SELECT DepartmentID
    FROM Employees
    GROUP BY DepartmentID
    HAVING COUNT(*) > 1
);
```

**Explanation:** Finds employees who work in departments having more than one employee.

![Employees in Departments](employees-in-departments.png)

## 3. Employee with the Highest Salary

```sql
SELECT *
FROM Employees
WHERE Salary = (
    SELECT MAX(Salary)
    FROM Employees
);
```

**Explanation:** Finds the employee who receives the highest salary.

![Highest Salary Employee](highest-salary-employee.png)

## 4. Employees Earning More Than Their Department Average

```sql
SELECT *
FROM Employees E
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employees
    WHERE DepartmentID = E.DepartmentID
);
```

**Explanation:** Finds employees whose salary is higher than their own department's average salary.

![Above Department Average](above-department-average.png)

## Conclusion

Practiced SQL subqueries using AVG(), MAX(), GROUP BY, HAVING and IN.
