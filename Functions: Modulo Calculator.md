# Functions in Python: Modulo Calculator

## Aim
To write a Python program that defines a function accepting two numbers and returning their modulo using the % operator.

## Algorithm
1. Define a function modulo(a, b) that returns a % b.
2. Read two integers from the user.
3. Call the function with the two values.
4. Print the returned remainder.

## Program
```python
def modulo(a, b):
    return a % b

first = int(input("Enter first number: "))
second = int(input("Enter second number: "))
print("Modulo result:", modulo(first, second))
```

## Output
```
Enter first number: 17
Enter second number: 5
Modulo result: 2
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
