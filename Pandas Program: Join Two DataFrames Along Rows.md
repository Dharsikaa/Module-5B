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
```
import pandas as pd

student_data1 = pd.DataFrame({
    'name': ['Anna', 'James'],
    'marks': [85, 90]
})

student_data2 = pd.DataFrame({
    'name': ['Peter', 'John'],
    'marks': [80, 95]
})

result = pd.concat([student_data1, student_data2], axis=0)

print(result)
```
## Output
```
    name  marks
0   Anna     85
1  James     90
0  Peter     80
1   John     95
```
## Result
Thus, the Python program to join two DataFrames along rows using pd.concat() was successfully executed.
