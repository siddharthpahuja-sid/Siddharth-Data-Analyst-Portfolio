
# 01. Python Basics

## 1. Introduction to Python

Python is a high-level programming language widely used for data analysis, automation and data visualization.

## 2. Variables

Variables are used to store data values.

### Code
```python
name = "Rahul"
age = 23
salary = 25000

print(name)
print(age)
print(salary)
```

### Output
```text
Rahul
23
25000
```

**Explanation:** Variables store values that can be used later in a Python program.

## 3. Data Types

Python has different data types:

- int – Integer numbers
- float – Decimal numbers
- str – Text
- bool – True or False

### Code
```python
a = 10
b = 10.5
c = "Python"
d = True

print(type(a))
print(type(b))
print(type(c))
print(type(d))
```

### Output
```text
<class 'int'>
<class 'float'>
<class 'str'>
<class 'bool'>
```

**Explanation:** The `type()` function tells us the data type of a variable.

## 4. Arithmetic Operations

Python supports mathematical operations.

### Code
```python
a = 20
b = 10

print(a + b)
print(a - b)
print(a * b)
print(a / b)
```

### Output
```text
30
10
200
2.0
```

**Explanation:** We can perform addition, subtraction, multiplication and division using Python.

## 5. Conditional Statements (If-Else)

Conditional statements help us make decisions based on conditions.

### Code
```python
sales = 50000

if sales > 30000:
    print("Good Sales")
else:
    print("Low Sales")
```

### Output
```text
Good Sales
```

**Explanation:** If the sales value is greater than 30000, Python prints Good Sales. Otherwise, it prints Low Sales.

## 6. Loops

Loops are used to execute a block of code multiple times.

### For Loop

```python
for i in range(1, 6):
    print(i)
```

### Output
```text
1
2
3
4
5
```

### While Loop

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

### Output
```text
1
2
3
4
5
```

**Explanation:** Both loops execute statements repeatedly until their stopping condition is reached.

## Summary

In this section, I covered:

- Variables
- Data Types
- Arithmetic Operations
- Conditional Statements
- For Loops
- While Loops

