``` python

import math
import numpy as np

mat = np.array(
    [[1,2],
     [3,2]]
)

vec = np.array([1,2])

matInv = np.linalg.inv(mat)

print(np.dot(mat, vec))

print("determinant of A = ", np.linalg.det(mat))
print("determinant of Ainv = ", np.linalg.det(matInv))

print(mat)
print(matInv)

I = np.dot(mat, matInv) #mat.dot(matInv)
print(I)

print(vec)

```