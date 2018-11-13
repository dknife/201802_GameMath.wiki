``` python

import math
import numpy as np

p = np.array([1,2,0])
p1 = np.array([1,1,1])
p2 = np.array([-1,0,-1])
p3 = np.array([2,0,-3])


def normal(p1,p2,p3) :
    u, v = p2 - p1, p3 - p1
    N = np.cross(u, v)
    return N / np.linalg.norm(N)


def distance(p, p1,p2,p3):
    N = normal(p1, p2, p3)
    vec = p-p3
    return np.dot(vec, N)

def prj(p, p1, p2, p3):
    N = normal(p1, p2, p3)
    d = distance(p, p1, p2, p3)
    p_prj = p -d*N
    return p_prj


p_prj = prj(p, p1, p2, p3)
print(p_prj)
print(distance(p_prj, p1, p2, p3))

```