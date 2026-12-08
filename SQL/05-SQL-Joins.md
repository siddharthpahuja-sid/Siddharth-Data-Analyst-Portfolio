
# SQL Joins

This section covers different types of SQL Joins using MySQL.

## Database Setup

First, create a Departments table.

```sql
CREATE TABLE Departments (
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

INSERT INTO Departments VALUES
(1, 'IT'),
(2, 'HR'),
(3, 'Sales'),
(4, 'Marketing');
```

Add DepartmentID to Employees table.

```sql
ALTER TABLE Employees
ADD DepartmentID INT;

UPDATE Employees
SET DepartmentID = 1 WHERE EmployeeID IN (1, 4);

UPDATE Employees
SET DepartmentID = 2 WHERE EmployeeID = 2;

UPDATE Employees
SET DepartmentID = 3 WHERE EmployeeID IN (3, 5);
```

## 1. INNER JOIN

```sql
SELECT Employees.EmployeeName,
       Departments.DepartmentName
FROM Employees
INNER JOIN Departments
ON Employees.DepartmentID = Departments.DepartmentID;
```

**Explanation:** Returns only matching records from both tables.

**Screenshot:** `inner-join.png`

![INNER JOIN](inner-join.png)

## 2. LEFT JOIN

```sql
SELECT Employees.EmployeeName,
       Departments.DepartmentName
FROM Employees
LEFT JOIN Departments
ON Employees.DepartmentID = Departments.DepartmentID;
```

**Explanation:** Returns all employees and their matching departments.

**Screenshot:** `left-join.png`

![LEFT JOIN](left-join.png)

## 3. RIGHT JOIN

```sql
SELECT Employees.EmployeeName,
       Departments.DepartmentName
FROM Employees
RIGHT JOIN Departments
ON Employees.DepartmentID = Departments.DepartmentID;
```

**Explanation:** Returns all departments, including departments without employees.

**Screenshot:** `right-join.png`

![RIGHT JOIN](right-join.png)

## 4. CROSS JOIN

```sql
SELECT Employees.EmployeeName,
       Departments.DepartmentName
FROM Employees
CROSS JOIN Departments;
```

**Explanation:** Returns every possible combination of employees and departments.

**Screenshot:** `cross-join.png`

![CROSS JOIN](cross-join.png)

## 5. SELF JOIN

```sql
SELECT A.EmployeeName AS Employee1,
       B.EmployeeName AS Employee2,
       A.DepartmentID
FROM Employees A
JOIN Employees B
ON A.DepartmentID = B.DepartmentID
AND A.EmployeeID < B.EmployeeID;
```

**Explanation:** Joins a table with itself to find employees working in the same department.

**Screenshot:** `self-join.png`

![SELF JOIN](self-join.png)

---

## Skills Covered

- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- CROSS JOIN
- SELF JOIN
