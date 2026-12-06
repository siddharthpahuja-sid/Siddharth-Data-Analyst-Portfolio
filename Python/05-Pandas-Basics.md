
# Pandas Basics

Pandas is a Python library used for data analysis, data manipulation and working with datasets.

## 1. Import Pandas

```python
import pandas as pd
```

Pandas is commonly imported using the alias `pd`.

## 2. Creating a DataFrame

A DataFrame is a table-like structure containing rows and columns.

```python
import pandas as pd

data = {
    "Name": ["Rahul", "Amit", "Priya"],
    "Age": [23, 25, 24],
    "Salary": [25000, 30000, 28000]
}

df = pd.DataFrame(data)

print(df)
```

**Output:**
```text
    Name  Age  Salary
0  Rahul   23   25000
1   Amit   25   30000
2  Priya   24   28000
```

## 3. Viewing Dataset Information

```python
print(df.head(2))
print(df.shape)
print(df.columns)
```

**Output:**
```text
    Name  Age  Salary
0  Rahul   23   25000
1   Amit   25   30000

(3, 3)

Index(['Name', 'Age', 'Salary'], dtype='object')
```

**Explanation:**
- `head()` displays the first rows.
- `shape` returns the number of rows and columns.
- `columns` displays column names.

## 4. Selecting Columns

```python
print(df["Name"])
```

**Output:**
```text
0    Rahul
1     Amit
2    Priya
Name: Name, dtype: object
```

## 5. Filtering Data

```python
high_salary = df[df["Salary"] > 27000]

print(high_salary)
```

**Output:**
```text
    Name  Age  Salary
1   Amit   25   30000
2  Priya   24   28000
```

## 6. Basic Statistics

```python
print(df["Salary"].mean())
print(df["Salary"].max())
print(df["Salary"].min())
```

**Output:**
```text
27666.666666666668
30000
25000
```

## Summary

- Pandas is used for data analysis.
- DataFrame stores data in rows and columns.
- `head()` displays the first rows.
- `shape` shows dataset dimensions.
- Filtering helps select specific records.
- `mean()`, `max()` and `min()` perform calculations.
