
# Seaborn Visualization

Seaborn is a Python library used to create attractive statistical charts and visualizations.

## 1. Import Seaborn

```python
import seaborn as sns
import matplotlib.pyplot as plt
```

## 2. Creating a Dataset

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

data = {
    "Department": ["IT", "HR", "Sales", "IT", "HR", "Sales"],
    "Salary": [40000, 30000, 35000, 50000, 32000, 45000],
    "Age": [25, 30, 28, 27, 32, 29]
}

df = pd.DataFrame(data)
```

## 3. Bar Plot

A bar plot compares values across different categories.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

data = {
    "Department": ["IT", "HR", "Sales", "IT", "HR", "Sales"],
    "Salary": [40000, 30000, 35000, 50000, 32000, 45000],
    "Age": [25, 30, 28, 27, 32, 29]
}

df = pd.DataFrame(data)

plt.figure(figsize=(8, 5))

sns.barplot(data=df, x="Department", y="Salary")

plt.title("Average Salary by Department")
plt.xlabel("Department")
plt.ylabel("Average Salary")

plt.savefig("seaborn-bar-plot.png", bbox_inches="tight")
plt.show()
```

**Visualization:**

![Average Salary by Department](seaborn-bar-plot.png)

## 4. Count Plot

A count plot displays the number of observations in each category.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

data = {
    "Department": ["IT", "HR", "Sales", "IT", "HR", "Sales"]
}

df = pd.DataFrame(data)

plt.figure(figsize=(8, 5))

sns.countplot(data=df, x="Department")

plt.title("Employee Count by Department")
plt.xlabel("Department")
plt.ylabel("Number of Employees")

plt.savefig("seaborn-count-plot.png", bbox_inches="tight")
plt.show()
```

**Visualization:**

![Employee Count by Department](seaborn-count-plot.png)

## 5. Box Plot

A box plot displays the distribution of numerical data and helps identify potential outliers.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

data = {
    "Department": ["IT", "HR", "Sales", "IT", "HR", "Sales"]
}

df = pd.DataFrame(data)

plt.figure(figsize=(8, 5))

sns.countplot(data=df, x="Department")

plt.title("Employee Count by Department")
plt.xlabel("Department")
plt.ylabel("Number of Employees")

plt.savefig("seaborn-count-plot.png", bbox_inches="tight")
plt.show()
```

**Visualization:**

![Salary Distribution by Department](seaborn-box-plot.png)

## 6. Heatmap

A heatmap displays relationships between numerical variables using colors.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

data = {
    "Salary": [40000, 30000, 35000, 50000, 32000, 45000],
    "Age": [25, 30, 28, 27, 32, 29],
    "Experience": [2, 5, 3, 4, 6, 5]
}

df = pd.DataFrame(data)

correlation = df.corr()

plt.figure(figsize=(7, 5))

sns.heatmap(correlation, annot=True, cmap="coolwarm", fmt=".2f")

plt.title("Employee Data Correlation Heatmap")

plt.savefig("seaborn-heatmap.png", bbox_inches="tight")
plt.show()
```

**Visualization:**

![Employee Data Correlation Heatmap](seaborn-heatmap.png)

## Summary

- Seaborn is used for statistical data visualization.
- Bar plots compare categories.
- Count plots show category counts.
- Box plots display data distribution.
- Heatmaps visualize correlations.

