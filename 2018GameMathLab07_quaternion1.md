### main.py
``` python
import numpy as np

def QuaternionAdd(q1, q2):
    return q1 + q2

def QuaternionMult(q1, q2):
    s1 = q1[0]
    v1 = q1[1:4]
    s2 = q2[0]
    v2 = q2[1:4]

    res = np.array([0,0,0,0])
    res[0] = s1*s2 - np.dot(v1, v2)
    v = s1*v2+s2*v1+np.cross(v1,v2)
    res[1:4] = v
    return res

q1 = np.array([1, 1,1,1])
q2 = np.array([2, 1,2,2])

q1q2 = QuaternionMult(q1, q2)

print(q1q2)


```