# Distance-Program

## This program is about calculating the distance formula on the Cartesian Plane.
import math

# Asks the user to input the coordinates of the first point
x1=float(input("x1:"))
y1=float(input("y1:"))

# Asks the user to input the coordinates of the second point
x2=float(input("x2:"))
y2=float(input("y2:"))

# The formula for the Distance
d=math.sqrt(math.pow(x2-x1,2)+math.pow(y2-y1,2))

# Displays the calculated distance
print(d)
