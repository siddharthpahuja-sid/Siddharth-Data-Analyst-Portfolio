
# Python Collections

Python provides different collection types to store multiple values.

## 1. Lists

Lists store multiple values in a single variable. Lists are changeable.

```python
fruits = ["Apple", "Banana", "Mango"]

print(fruits)
print(fruits[0])

fruits.append("Orange")
print(fruits)
```

**Output:**
```text
['Apple', 'Banana', 'Mango']
Apple
['Apple', 'Banana', 'Mango', 'Orange']
```

**Explanation:**
- Lists store multiple items.
- Indexing starts from 0.
- append() adds a new item.

## 2. Tuples

Tuples store multiple values and cannot be changed after creation.

```python
colors = ("Red", "Green", "Blue")

print(colors)
print(colors[1])
```

**Output:**
```text
('Red', 'Green', 'Blue')
Green
```

**Explanation:**
- Tuples are ordered.
- Tuple values cannot be modified.

## 3. Dictionaries

Dictionaries store information in key-value pairs.

```python
student = {
    "name": "Rahul",
    "age": 23,
    "course": "Data Analytics"
}

print(student["name"])
print(student["age"])
print(student["course"])
```

**Output:**
```text
Rahul
23
Data Analytics
```

**Explanation:**
- Data is stored as key-value pairs.
- Values can be accessed using their keys.

## 4. Sets

Sets store unique values and automatically remove duplicates.

```python
numbers = {10, 20, 30, 20, 10}

print(sorted(numbers))
```

**Output:**
```text
[10, 20, 30]
```

**Explanation:**
- Sets contain unique values.
- Duplicate values are removed.
- Sets are unordered.

## Summary

| Collection | Main Feature |
|---|---|
| List | Ordered and changeable |
| Tuple | Ordered and unchangeable |
| Dictionary | Key-value pairs |
| Set | Unique values |
