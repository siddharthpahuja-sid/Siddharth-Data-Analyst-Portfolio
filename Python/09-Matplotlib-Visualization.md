
# Matplotlib Visualization

Matplotlib is a Python library used to create charts and graphs for data visualization.

## 1. Import Matplotlib

```python
import matplotlib.pyplot as plt
```

## 2. Bar Chart

A bar chart is used to compare values across different categories.

```python
import matplotlib.pyplot as plt

cities = ["Ahmedabad", "Mumbai", "Delhi", "Pune"]
sales = [50000, 70000, 60000, 40000]

plt.bar(cities, sales)

plt.title("City Wise Sales")
plt.xlabel("Cities")
plt.ylabel("Sales")

plt.show()
```

**Visualization:**

![City Wise Sales](city-sales-chart.png)

## 3. Line Chart

A line chart is used to show trends over time.

```python
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr"]
sales = [20000, 30000, 25000, 40000]

plt.plot(months, sales, marker="o")

plt.title("Monthly Sales Trend")
plt.xlabel("Months")
plt.ylabel("Sales")

plt.show()
```

**Visualization:**

![Monthly Sales Line Chart](monthly-sales-line-chart.png)

## 4. Pie Chart

A pie chart shows the percentage distribution of categories.

```python
import matplotlib.pyplot as plt

products = ["Laptop", "Mobile", "Tablet"]
sales = [50, 30, 20]

plt.pie(sales, labels=products, autopct="%1.1f%%")

plt.title("Product Sales Distribution")

plt.show()
```

**Visualization:**

A pie chart showing the percentage share of each product.

## 5. Histogram

A histogram displays the distribution of numerical data.

```python
import matplotlib.pyplot as plt

ages = [22, 25, 23, 30, 28, 25, 24, 32, 29, 26]

plt.hist(ages, bins=5)

plt.title("Age Distribution")
plt.xlabel("Age")
plt.ylabel("Frequency")

plt.show()
```

**Visualization:**

A histogram showing how age values are distributed.

## Summary

- Matplotlib is used for data visualization.
- Bar charts compare categories.
- Line charts show trends.
- Pie charts show percentage distribution.
- Histograms show numerical data distribution.
