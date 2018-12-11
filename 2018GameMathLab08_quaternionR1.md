``` python
import numpy as np
import math

def QuaternionAdd(q1, q2):
    return q1 + q2

def QuaternionMult(q1, q2):
    s1 = q1[0]
    v1 = q1[1:4]
    s2 = q2[0]
    v2 = q2[1:4]

    res = np.array([0.0, 0.0, 0.0, 0.0])
    res[0] = s1*s2 - np.dot(v1, v2)
    v = s1*v2+s2*v1+np.cross(v1,v2)
    res[1:4] = v
    return res

p = np.array([0.0, 0,0,-1])

c = math.cos(math.radians(45))
s = math.sin(math.radians(45))

r = np.array([c, s*1.0, s*0.0, s*0.0])
rC = np.array([c, -s*1.0, -s*0.0, -s*0.0])

# pNew = r * p * rC
pNew = QuaternionMult(QuaternionMult(r, p), rC)

print(pNew)
```





