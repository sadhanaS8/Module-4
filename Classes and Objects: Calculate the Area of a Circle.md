# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula:  
   Area = pi *r^2 
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program

```
import math


class cse:

  def mech(self, r):
    print(math.pi * r * r)


r = float(input())
obj = cse()
obj.mech(r)
```

## Output
<img width="1270" height="617" alt="image" src="https://github.com/user-attachments/assets/d6b8fc01-a4b1-4ef1-b9f2-8c993ad90703" />




## Result
Thus, the Python program to calculate the area of a circle using the class cse and the method mech was written and executed successfully, and the output was verified.
