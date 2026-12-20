# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

```
import numpy as np

rows = int(input("Enter the number of rows: "))
cols = int(input("Enter the number of columns: "))

print("Enter the elements of the 2D array row by row (space-separated):")
elements = []
for i in range(rows):
    row_values = list(map(int, input(f"Row {i + 1}: ").split()))
    if len(row_values) != cols:
        raise ValueError(f"Expected {cols} elements, got {len(row_values)}.")
    elements.append(row_values)

arr = np.array(elements)

new_col = np.array(list(map(int, input(f"Enter {rows} elements for the new second column (space-separated): ").split())))
if len(new_col) != rows:
    raise ValueError(f"Expected {rows} elements for the new column, got {len(new_col)}.")

arr_deleted = np.delete(arr, 1, axis=1)

updated_arr = np.insert(arr_deleted, 1, new_col, axis=1)

print("\nOriginal 2D Array:")
print(arr)

print("\nUpdated 2D Array (Second Column Replaced):")
print(updated_arr)
```
## Output
```
Enter the number of rows: 3
Enter the number of columns: 3
Enter the elements of the 2D array row by row (space-separated):
Row 1: 10 20 30
Row 2: 40 50 60
Row 3: 70 80 90
Enter 3 elements for the new second column (space-separated): 99 88 77

Original 2D Array:
[[10 20 30]
 [40 50 60]
 [70 80 90]]

Updated 2D Array (Second Column Replaced):
[[10 99 30]
 [40 88 60]
 [70 77 90]]
```
## Result
The NumPy program successfully accepts a 2D array and a new column from the user, deletes the second column (index 1) using np.delete(), inserts the new column at the same position using np.insert(), and prints the updated array.
