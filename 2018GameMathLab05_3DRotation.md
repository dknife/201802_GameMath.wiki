``` python

import numpy as np
import math

# (3,7, 2)을 y축으로 25도 회전하라.

def rotationMatrixY(degree) :
    rad = math.radians(degree)
    c = math.cos(rad)
    s = math.sin(rad)

    # make rotation matrix
    M = np.array([
        [c, 0, s],
        [0, 1, 0],
        [-s, 0, c]
    ])

    # return the matrix
    return M


p = np.array([3,7,2])

for i in range(360):
    R = rotationMatrixY(float(i))
    print(R.dot(p), np.linalg.det(R))

```