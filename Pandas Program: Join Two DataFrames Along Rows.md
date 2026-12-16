# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program

```python
import pandas as pd

student_data1 = pd.DataFrame({'name': ['Anu', 'Ravi'], 'marks': [85, 90]})
student_data2 = pd.DataFrame({'name': ['Meena', 'Kiran'], 'marks': [88, 92]})
result = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)
print(result)
```

**Explanation:** axis=0 stacks rows; ignore_index creates a fresh sequential index.

## Output

Expected sample output:
```text
    name  marks
0    Anu     85
1   Ravi     90
2  Meena     88
3  Kiran     92
```

## Result

The program demonstrates the specified Python concept.
