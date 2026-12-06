
# NumPy Basics

NumPy is a Python library used for numerical calculations and working with arrays.

## 1. Import NumPy

```python
import numpy as np
```

NumPy is commonly imported using the alias `np`.

## 2. Creating an Array

```python
import numpy as np

numbers = np.array([10, 20, 30, 40, 50])

print(numbers)
```

**Output:**
```text
[10 20 30 40 50]
```

**Explanation:**
- `np.array()` creates an array.
- Arrays store multiple values.

## 3. Array Calculations

```python
import numpy as np

sales = np.array([1000, 2000, 3000, 4000])

print("Total Sales:", np.sum(sales))
print("Average Sales:", np.mean(sales))
print("Maximum Sales:", np.max(sales))
print("Minimum Sales:", np.min(sales))
```

**Output:**
```text
Total Sales: 10000
Average Sales: 2500.0
Maximum Sales: 4000
Minimum Sales: 1000
```

## 4. Array Operations

```python
import numpy as np

prices = np.array([100, 200, 300])

print(prices + 50)
print(prices * 2)
```

**Output:**
```text
[150 250 350]
[200 400 600]
```

**Explanation:**
NumPy performs calculations on all array elements at once.

## 5. Finding Array Information

```python
import numpy as np

numbers = np.array([10, 20, 30, 40, 50])

print("Array Size:", numbers.size)
print("Array Dimensions:", numbers.ndim)
print("Array Shape:", numbers.shape)
```

**Output:**
```text
Array Size: 5
Array Dimensions: 1
Array Shape: (5,)
```

## Summary

- NumPy is used for numerical calculations.
- Arrays store multiple values.
- `np.sum()` calculates the total.
- `np.mean()` calculates the average.
- `np.max()` and `np.min()` find maximum and minimum values.
- NumPy makes numerical operations easier and faster.
