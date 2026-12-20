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

student_data1 = {'Name': ['Akshaya', 'Anu'],
                 'Age': [18, 19]}

student_data2 = {'Name': ['Ravi', 'Kumar'],
                 'Age': [20, 21]}

df1 = pd.DataFrame(student_data1)
df2 = pd.DataFrame(student_data2)

df3 = pd.concat([df1, df2], axis=0)

print(df3)
```

## Output
<img width="627" height="305" alt="image" src="https://github.com/user-attachments/assets/5caec32d-4a1c-4468-8bd3-dc5bd0eb0626" />

## Result
Thus, the Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.
