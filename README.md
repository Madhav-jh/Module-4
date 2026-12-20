# 1. Class and Objects: Multiplication and Floor Division using if...elif

## 🎯 Aim
To write a Python program to perform multiplication and floor division using a class named `CSE` with `if...elif` statements.

## 🧠 Algorithm
1. Create a class `CSE`.
2. Define the function `setvalues(self,a,b)` to set the values of `a` and `b`.
3. Define the function `mul(self)` to print the product of `a` and `b`.
4. Define the function `div(self)` to print the floor division of `a` by `b`.
5. Read two integers `a` and `b` from the user and create an object `c` of the class `CSE`.
6. Call `c.setvalues(a,b)`.
7. Repeat the following using a `while True` loop:
   - Read the `choice` from the user.
   - If `choice` is 1, perform multiplication.
   - Else if `choice` is 2, perform floor division.
   - Else if `choice` is 0, print `"Exiting!"` and stop the loop.
   - Else, print the invalid choice message.
8. End the program.

## 🧾 Program
```py
class CSE:
    def setvalues(self,a,b):
        self.a=a
        self.b=b
    def mul(self):
        print("Result: ",self.a*self.b)
    def div(self):
        print("Result: ",self.a//self.b)
a=int(input())
b=int(input())
c=CSE()
c.setvalues(a,b)
while True:
    choice=int(input())
    if choice==1:
        c.mul()
    elif choice==2:
        c.div()
    elif choice==0:
        print("Exiting!")
        break;
    else:
        print("invalid choice")
```

## Output
<img width="532" height="230" alt="Screenshot 2026-12-20 213441" src="https://github.com/user-attachments/assets/1f4f874d-3a39-4ae8-8388-e20aa8372789" />




## Result
Successfully wrote a Python program to perform multiplication and floor division using a class and `if...elif` statements.


# 2. Class and Method: Pet Moving

## 🎯 Aim
To write a Python program to create a class named `pet` and a method named `move` which prints that the given animal is moving.

## 🧠 Algorithm
1. Create a class `pet`.
2. Define the method `move(self,name)` inside the class.
3. Store the name in `self.name`.
4. Print the name followed by `"is moving!"`.
5. Print the name on the next line.
6. Read the animal name from the user and store it in `n`.
7. Create an object of the class `pet` and call `move(n)`.
8. End the program.

## 🧾 Program
```py
class pet:
    def move(self,name):
        self.name=name
        print(self.name,"is moving!")
        print(self.name)
n=input()
pet().move(n)
```

## Output
<img width="447" height="188" alt="Screenshot 2026-12-20 213450" src="https://github.com/user-attachments/assets/457bda74-aad6-4c1a-84e0-b40caf8f294a" />





## Result
Successfully wrote a Python program to create a class `pet` with a method `move` that prints the given animal is moving.


# 3. Dictionary of Factorials

## 🎯 Aim
To write a Python program that asks the user to enter an integer `n` and prints a dictionary whose keys are integers and whose values are their factorials.

## 🧠 Algorithm
1. Read an integer `n` from the user.
2. Create an empty dictionary `d` and set `f=1`.
3. Repeat for each `i` in `range(1,n)`:
   - Multiply `f` by `i`.
   - Store `f` in the dictionary with key `i`.
4. Print the dictionary `d`.
5. End the program.

## 🧾 Program
```py
n=int(input())
d={}
f=1
for i in range(1,n):
    f=f*i
    d[i]=f
print("The obtained dictionary is d = ",d)
```

## Output
<img width="788" height="151" alt="Screenshot 2026-12-20 213457" src="https://github.com/user-attachments/assets/713fc486-d2b3-4b15-bd50-a7d39ca02b53" />




## Result
Successfully wrote a Python program to create a dictionary of integers and their factorials.


# 4. Exception Handling: AttributeError using pass

## 🎯 Aim
To write a Python program to handle the error caused by `.get()` (which is not a list method) using the `pass` keyword so that the program does not throw an error.

## 🧠 Algorithm
1. Create a list `a` with the values `[1, 3, 5]`.
2. Use a `try` block and call `a.get(0)`.
3. Use an `except AttributeError` block and place `pass` inside it.
4. Print the list `a`.
5. End the program.

## 🧾 Program
```py
a = [1, 3, 5]
try:
    a.get(0)
except AttributeError:
    pass
print(a)
```

## Output
<img width="597" height="143" alt="Screenshot 2026-12-20 213504" src="https://github.com/user-attachments/assets/861870f3-a472-4d2b-b9c8-4957f9330de9" />




## Result
Successfully wrote a Python program that handles the `AttributeError` using the `pass` keyword.


# 5. Traffic Determination using if...elif...else

## 🎯 Aim
To write a Python program to determine the traffic based on the fraction of roadways covered.

## 🧠 Algorithm
1. Read the traffic fraction from the user and store it in `a`.
2. Check if `a > 0.5`.
   - If true, print `"High Traffic!"`.
3. Else check if `a > 0.25`.
   - If true, print `"Medium Traffic"`.
4. Else, print `"Low Traffic"`.
5. End the program.

## 🧾 Program
```py
a=float(input())
if a>0.5:
    print("High Traffic!")
elif a>0.25 :
    print("Medium Traffic")
else:
    print("Low Traffic")
```

## Output
<img width="436" height="182" alt="Screenshot 2026-12-20 213517" src="https://github.com/user-attachments/assets/b12fb96c-001e-4ad3-8f15-bbc435b4902e" />



## Result
Successfully wrote a Python program to determine the traffic based on the fraction of roadways covered.
