
# Pandas Data Analysis

Pandas provides useful functions to analyze datasets, group records and calculate business insights.

## 1. Creating a Sales Dataset

```python
import pandas as pd

data = {
    "City": ["Ahmedabad", "Mumbai", "Delhi", "Ahmedabad", "Mumbai"],
    "Product": ["Laptop", "Mobile", "Laptop", "Mobile", "Laptop"],
    "Sales": [50000, 20000, 60000, 25000, 55000]
}

df = pd.DataFrame(data)

print(df)
```

**Output:**
```text
        City Product  Sales
0  Ahmedabad  Laptop  50000
1     Mumbai  Mobile  20000
2      Delhi  Laptop  60000
3  Ahmedabad  Mobile  25000
4     Mumbai  Laptop  55000
```

## 2. Sorting Data

```python
sorted_data = df.sort_values(by="Sales", ascending=False)

print(sorted_data)
```

**Output:**
```text
        City Product  Sales
2      Delhi  Laptop  60000
4     Mumbai  Laptop  55000
0  Ahmedabad  Laptop  50000
3  Ahmedabad  Mobile  25000
1     Mumbai  Mobile  20000
```

**Explanation:**
- `sort_values()` sorts records.
- `ascending=False` sorts from highest to lowest.

## 3. GroupBy Analysis

```python
city_sales = df.groupby("City")["Sales"].sum()

print(city_sales)
```

**Output:**
```text
City
Ahmedabad    75000
Delhi        60000
Mumbai       75000
Name: Sales, dtype: int64
```

**Explanation:**

- `groupby()` groups records based on a column.
- `sum()` calculates total sales for each city.

## 4. Aggregation

```python
print(df["Sales"].sum())
print(df["Sales"].mean())
print(df["Sales"].max())
print(df["Sales"].min())
```

**Output:**
```text
210000
42000.0
60000
20000
```

## 5. Multiple Aggregations

```python
summary = df.groupby("City")["Sales"].agg(
    ["sum", "mean", "count"]
)

print(summary)
```

**Output:**
```text
              sum     mean  count
City
Ahmedabad   75000  37500.0      2
Delhi       60000  60000.0      1
Mumbai      75000  37500.0      2
```

**Explanation:**

- `sum` calculates total sales.
- `mean` calculates average sales.
- `count` counts records.

## 6. Filtering Records

```python
high_sales = df[df["Sales"] > 40000]

print(high_sales)
```

**Output:**
```text
        City Product  Sales
0  Ahmedabad  Laptop  50000
2      Delhi  Laptop  60000
4     Mumbai  Laptop  55000
```

## Summary

- `sort_values()` sorts records.
- `groupby()` groups data.
- `sum()` calculates totals.
- `mean()` calculates averages.
- `agg()` performs multiple calculations.
- Filtering helps find specific records.
