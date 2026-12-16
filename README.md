# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program

 a = 16

 b = bin(a)

 print("Binary representation:", b)

## Output
<img width="718" height="130" alt="image" src="https://github.com/user-attachments/assets/d2fa45fc-82ba-492a-a83a-35a5c5bea1f4" />


## Result
Thus,the Python program to convert the number **16** into its **binary representation** using built-in Python functions  was executed successfully and the output was verified.

# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program

def result(a,b):

    print("Modulo:", a%b)

a = int(input("Enter first number: "))

b = int(input("Enter second number: "))

result(a,b)

## Output
<img width="720" height="216" alt="image" src="https://github.com/user-attachments/assets/0ee6b526-0085-49af-8798-90df0c13b02e" />


## Result
Thus, the python program that defines a function which accepts two values and returns their **modulo** using the `%` operator was executed successfully and the output was verified.

# Lambda Function in Python: Addition of Two Numbers

## 🎯 Aim
To write a Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum.

## 🧠 Algorithm
1. Get two integer inputs from the user.
2. Use a **lambda function** to define a function `f` that returns `a + b`.
3. Call the function with the user inputs and print the result.

## 🧾 Program

a = int(input("Enter first number: "))

b = int(input("Enter second number: "))

f = lambda a, b: a +b

print("Sum:", f(a,b))

## Output
<img width="646" height="250" alt="image" src="https://github.com/user-attachments/assets/8c418d82-57a3-4d25-83a4-8d8fab41170d" />


## Result
Thus, the Python program that defines a **lambda function** which takes two arguments `a` and `b`, and returns their sum was executed successfully and the output was verified.
