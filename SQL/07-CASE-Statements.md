
# SQL CASE Statements

This section covers SQL CASE statements using MySQL.

CASE statements are used to apply conditions and return different values based on those conditions.

## 1. Salary Category

```sql
SELECT
    EmployeeName,
    Salary,
    CASE
        WHEN Salary >= 45000 THEN 'High Salary'
        WHEN Salary >= 35000 THEN 'Medium Salary'
        ELSE 'Low Salary'
    END AS Salary_Category
FROM Employees;
```

**Explanation:** Categorizes employees based on their salary.

![Salary Category](salary-category.png)

## 2. Department Category

```sql
SELECT
    EmployeeName,
    Department,
    CASE
        WHEN Department = 'IT' THEN 'Technical'
        WHEN Department = 'HR' THEN 'Human Resources'
        ELSE 'Other Department'
    END AS Department_Category
FROM Employees;
```

**Explanation:** Groups departments into different categories.

![Department Category](department-category.png)

## 3. Salary Status

```sql
SELECT
    EmployeeName,
    Salary,
    CASE
        WHEN Salary >= 40000 THEN 'Above Target'
        ELSE 'Below Target'
    END AS Salary_Status
FROM Employees;
```

**Explanation:** Checks whether an employee's salary meets the target of 40000.

![Salary Status](salary-status.png)

## 4. Sorting Using CASE

```sql
SELECT
    EmployeeName,
    Department,
    Salary
FROM Employees
ORDER BY
    CASE
        WHEN Department = 'IT' THEN 1
        WHEN Department = 'HR' THEN 2
        ELSE 3
    END;
```

**Explanation:** Sorts employees by department priority: IT first, HR second, and other departments afterward.

![Sorting Using CASE](sorting-using-case.png)

## Conclusion

Practiced SQL CASE statements using WHEN, THEN, ELSE and END to categorize and sort data.
