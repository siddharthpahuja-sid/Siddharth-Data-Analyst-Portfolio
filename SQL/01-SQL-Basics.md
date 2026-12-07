
# SQL Basics

SQL (Structured Query Language) is used to store, manage and retrieve data from relational databases.

## 1. Creating a Database

```sql
CREATE DATABASE CompanyDB;
```

This command creates a new database named CompanyDB.

## 2. Selecting a Database

```sql
USE CompanyDB;
```

This command selects the database for performing operations.

## 3. Creating a Table

```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    EmployeeName VARCHAR(50),
    Department VARCHAR(50),
    Salary INT
);
```

This command creates an Employees table with four columns.

## 4. Inserting Records

```sql
INSERT INTO Employees
(EmployeeID, EmployeeName, Department, Salary)
VALUES
(1, 'Rahul', 'IT', 40000),
(2, 'Amit', 'HR', 30000),
(3, 'Priya', 'Sales', 35000),
(4, 'Neha', 'IT', 50000),
(5, 'Karan', 'Sales', 45000);
```

This command inserts five employee records.

## 5. Selecting All Records

```sql
SELECT * FROM Employees;
```

**Output:**

| EmployeeID | EmployeeName | Department | Salary |
|---|---|---|---:|
| 1 | Rahul | IT | 40000 |
| 2 | Amit | HR | 30000 |
| 3 | Priya | Sales | 35000 |
| 4 | Neha | IT | 50000 |
| 5 | Karan | Sales | 45000 |

## 6. Selecting Specific Columns

```sql
SELECT EmployeeName, Salary
FROM Employees;
```

**Output:**

| EmployeeName | Salary |
|---|---:|
| Rahul | 40000 |
| Amit | 30000 |
| Priya | 35000 |
| Neha | 50000 |
| Karan | 45000 |

## 7. Using DISTINCT

```sql
SELECT DISTINCT Department
FROM Employees;
```

**Output:**

| Department |
|---|
| IT |
| HR |
| Sales |

DISTINCT returns unique values and removes duplicates from the result.

## 8. SQL Comments

```sql
-- This query displays all employee records

SELECT * FROM Employees;
```

Comments help explain SQL queries.

## Summary

- CREATE DATABASE creates a database.
- USE selects a database.
- CREATE TABLE creates a table.
- INSERT INTO adds records.
- SELECT retrieves data.
- DISTINCT returns unique values.
