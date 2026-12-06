
# Python Functions

Functions are reusable blocks of code that perform a specific task.

## 1. Creating a Function

```python
def greet():
    print("Hello, Welcome to Python!")

greet()
```

**Output:**
```text
Hello, Welcome to Python!
```

**Explanation:**
- `def` is used to create a function.
- `greet()` calls the function.
- We can reuse the same function whenever needed.

## 2. Function with Parameters

Parameters allow us to pass values into a function.

```python
def greet_user(name):
    print("Hello", name)

greet_user("Rahul")
greet_user("Amit")
```

**Output:**
```text
Hello Rahul
Hello Amit
```

## 3. Function with Return Statement

The return statement sends a result back from a function.

```python
def calculate_total(price, quantity):
    total = price * quantity
    return total

result = calculate_total(500, 3)

print("Total Sales:", result)
```

**Output:**
```text
Total Sales: 1500
```

## 4. Function for Data Analysis

Functions can help perform calculations on data.

```python
def calculate_average(numbers):
    average = sum(numbers) / len(numbers)
    return average

sales = [1000, 2000, 3000, 4000]

result = calculate_average(sales)

print("Average Sales:", result)
```

**Output:**
```text
Average Sales: 2500.0
```

## Summary

- Functions help reuse code.
- Parameters pass information into functions.
- Return statements send results back.
- Functions make code organized and easier to maintain.
