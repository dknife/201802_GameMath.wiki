``` python

import numpy as np
import math

# (3,7)을 27.5도 회전하라.

def rotationMatrix(degree) :
    rad = math.radians(degree)
    c = math.cos(rad)
    s = math.sin(rad)

    # make rotation matrix
    M = np.array([
        [c, -s],
        [s, c]
    ])

    # return the matrix
    return M


p = np.array([3,7])
R = rotationMatrix(271.23456)

print(R.dot(p))


```