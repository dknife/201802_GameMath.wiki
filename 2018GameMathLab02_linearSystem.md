``` python


import math
import numpy as np

mat = np.array(
    [
        [3,6,2,1,1,4,7],
        [4,1,1,1,1,2,3],
        [1,1,1,1,3,3,2],
        [1,1,2,1,2,2,2],
        [2,3,2,2,2,2,3],
        [3,2,2,3,3,2,1],
        [2,2,1,1,1,5,1]
    ]
)

matInv = np.linalg.inv(mat)

vec = np.array([0,5,7,9,10,8,15])
solution = matInv.dot(vec)

reproducedVec = mat.dot(solution)

print(solution)
print(vec)
print(reproducedVec)
```