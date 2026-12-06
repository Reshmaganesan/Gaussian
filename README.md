# Gaussian Elimination

## AIM:
To write a program to find the solution of a matrix using Gaussian Elimination.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. Read the number of unknowns n and the n × (n+1) augmented matrix.
2. Forward elimination: for each pivot row, subtract a multiple of it from the rows below to make the entries under the pivot zero (stop if a pivot is zero).
3. Back substitution: solve the last unknown first, then work upward to find the rest.
4. Print the solution X0, X1, ... to two decimal places.

## Program:
```
'''Program to solve a matrix using Gaussian elimination without partial pivoting.
Developed by: Reshma G
RegisterNumber: 212224040273
'''
import os
os.environ['OPENBLAS_NUM_THREADS']='1'
import numpy as np
import sys

#Reading number of unknowns
n = int(input())

#Making numpy array of nxn+1 size and initializing
#to zero for storing augmented matrix
a = np.zeros((n,n+1))

#Making numpy array of n size and initializing
#to zero for storing solution vector
x = np.zeros(n)

#Reading augmented matrix coefficients
for i in range(n):
    for j in range(n+1):
        a[i][j] = float(input())

#Applying Gauss Elimination
for i in range(n):
    if a[i][i] == 0.0:
        sys.exit('Divide by zero detected!')

    for j in range(i+1, n):
        ratio = a[j][i]/a[i][i]

        for k in range(n+1):
            a[j][k] = a[j][k] - ratio*a[i][k]

#Back Substitution
x[n-1] = a[n-1][n]/a[n-1][n-1]

for i in range(n-2, -1, -1):
    x[i] = a[i][n]

    for j in range(i+1, n):
        x[i] = x[i] - a[i][j]*x[j]

    x[i] = x[i]/a[i][i]

#Displaying solution
for i in range(n):
    print('X%d = %0.2f' % (i, x[i]), end=' ')
```

## Output:


<img width="1752" height="982" alt="Screenshot 2026-12-06 122709" src="https://github.com/user-attachments/assets/1d082f11-ab3e-492a-966f-21173b4f3413" />


## Result:
Thus the program to find the solution of a matrix using Gaussian Elimination is written and verified using python programming.

