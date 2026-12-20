# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
```python
import numpy as np

rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

print("Enter the elements row by row (space-separated):")
elements = []
for i in range(rows):
    row_values = list(map(int, input(f"Row {i + 1}: ").split()))
    if len(row_values) != cols:
        raise ValueError(f"Expected {cols} elements, got {len(row_values)}.")
    elements.append(row_values)

arr = np.array(elements)

sorted_arr = np.sort(arr, axis=0)

print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array (axis=0):")
print(sorted_arr)
```
## Output
```
Enter the number of rows: 3
Enter the number of columns: 3
Enter the elements row by row (space-separated):
Row 1: 34 12 89
Row 2: 7 45 23
Row 3: 56 9 67

Original 2D Array:
[[34 12 89]
 [ 7 45 23]
 [56  9 67]]

Column-wise Sorted 2D Array (axis=0):
[[ 7  9 23]
 [34 12 67]
 [56 45 89]]
```
## Result
The NumPy program successfully accepts a 2D array from the user, sorts each column independently in ascending order using np.sort(arr, axis=0), and displays both the original and column-wise sorted arrays.
