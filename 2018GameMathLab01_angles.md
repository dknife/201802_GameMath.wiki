``` python


import math
import numpy as np

p1 = np.array([1,1,1])
p2 = np.array([-1,0,-1])
p3 = np.array([2,0,-3])

def angleDegree(a, b, c):
    u, v = a-b, c-b
    dotProduct = np.dot(u, v)
    uLen = np.linalg.norm(u)
    vLen = np.linalg.norm(v)
    cosine = dotProduct/(uLen*vLen)
    radian = math.acos(cosine)
    return radian*180.0/3.141592

theta1 = angleDegree(p2, p1, p3)
theta2 = angleDegree(p1, p2, p3)
theta3 = angleDegree(p2, p3, p1)

totalAngle = theta1 + theta2 + theta3

print(theta1, theta2, theta3, totalAngle)


```