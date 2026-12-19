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
a=np.array(eval(input()))
b=np.array(eval(input()))
print('Printing Original array')
print(a)
print('Array after deleting column 2 on axis 1')
c=np.delete(a,1,axis=1)
print(c)
print('Array after inserting column 2 on axis 1')
d=np.insert(c,1,b,axis=1)
print(d)
```

## Output
<img width="937" height="690" alt="WhatsApp Image 2026-12-19 at 19 44 06" src="https://github.com/user-attachments/assets/2c7022f1-391d-47a4-a3d8-73b3e53eb37a" />

## Result
The program has been verified
