
# Pandas Data Cleaning

Data cleaning is the process of finding and fixing incorrect, missing or duplicate data.

## 1. Creating a Dataset

```python
import pandas as pd

data = {
    "Name": ["Rahul", "Amit", None, "Priya", "Amit"],
    "Age": [23, 25, 24, None, 25],
    "Salary": [25000, 30000, 28000, 35000, 30000]
}

df = pd.DataFrame(data)

print(df)
```

## 2. Checking Missing Values

```python
print(df.isnull().sum())
```

**Output:**
```text
Name      1
Age       1
Salary    0
dtype: int64
```

**Explanation:**

- `isnull()` identifies missing values.
- `sum()` counts missing values in each column.

## 3. Handling Missing Values

```python
df["Name"] = df["Name"].fillna("Unknown")
df["Age"] = df["Age"].fillna(df["Age"].mean())

print(df)
```

**Output:**
```text
      Name   Age  Salary
0    Rahul  23.0   25000
1     Amit  25.0   30000
2  Unknown  24.25 28000
3    Priya  24.25 35000
4     Amit  25.0   30000
```

**Explanation:**

- `fillna()` replaces missing values.
- We replaced missing names with "Unknown".
- Missing ages were replaced with the average age.

## 4. Removing Duplicate Records

```python
df = df.drop_duplicates()

print(df)
```

**Output:**
```text
      Name   Age  Salary
0    Rahul  23.0   25000
1     Amit  25.0   30000
2  Unknown  24.25 28000
3    Priya  24.25 35000
```

**Explanation:**

- `drop_duplicates()` removes duplicate rows.
- It helps maintain clean and accurate data.

## 5. Checking Data Types

```python
print(df.dtypes)
```

**Output:**
```text
Name       object
Age       float64
Salary      int64
dtype: object
```

**Explanation:**

- `dtypes` displays the data type of each column.
- It helps identify incorrect data types.

## 6. Final Dataset Information

```python
print("Rows and Columns:", df.shape)
print("Missing Values:", df.isnull().sum().sum())
print("Duplicate Rows:", df.duplicated().sum())
```

**Output:**
```text
Rows and Columns: (4, 3)
Missing Values: 0
Duplicate Rows: 0
```

## Summary

- `isnull()` identifies missing values.
- `fillna()` handles missing values.
- `drop_duplicates()` removes duplicate records.
- `dtypes` checks column data types.
- Data cleaning improves data quality.
