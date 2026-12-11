# RANK-OF-A-MATRIX
## Aim:
To write a python program to find the rank of a matrix
## Equipment’s required:
1. 	Hardware – PCs
2. 	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:
```
1. Start the program.
2. Import the `os` and `numpy` libraries.
3. Set the number of OpenBLAS threads to 1.
4. Create a matrix `A` using NumPy array.
5. Use the `matrix_rank()` function to calculate the rank of matrix A.
6. Store the calculated rank in the variable `solution`.
7. Display the rank using the `print()` statement.
8. Stop the program.


```
## Program:
```
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
a=np.array( [[5,-3,-10],[2,2,-3],[-3,-1,5]])
solution=np.linalg.matrix_rank(a)
print(solution)
```
## Output:
<img width="747" height="351" alt="image" src="https://github.com/user-attachments/assets/fd3fbb1b-a4da-40d6-88f5-c0291cf0a270" />

## Result:
Thus the rank for the given matrix is successfully solved by  using a python program.

