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

```python
import numpy as np

r, c = map(int, input().split())
a = np.array([list(map(int, input().split())) for i in range(r)]).reshape(r, c)
new_column = np.array(list(map(int, input().split())))
a = np.delete(a, 1, axis=1)
a = np.insert(a, 1, new_column, axis=1)
print(a)
```

**Explanation:** axis=1 selects columns. Supply at least two columns and one replacement value per row.

## Output

Sample input:
```text
2 3
1 2 3
4 5 6
9 8
```

Expected sample output:
```text
[[1 9 3]
 [4 8 6]]
```

## Result

The program demonstrates the specified Python concept.
