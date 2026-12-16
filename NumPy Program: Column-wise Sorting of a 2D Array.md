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

r, c = map(int, input().split())
a = np.array([list(map(int, input().split())) for i in range(r)]).reshape(r, c)
b = np.sort(a, axis=0)
print('Original array:')
print(a)
print('Sorted array:')
print(b)
```

**Explanation:** axis=0 sorts each column independently. Enter row and column counts followed by the rows.

## Output

Sample input:
```text
3 2
5 2
1 8
3 4
```

Expected sample output:
```text
Original array:
[[5 2]
 [1 8]
 [3 4]]
Sorted array:
[[1 2]
 [3 4]
 [5 8]]
```

## Result

The program demonstrates the specified Python concept.
