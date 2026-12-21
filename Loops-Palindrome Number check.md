# Loops in Python: Palindrome Number Checker

## Aim
To write a Python program that checks whether a given number is a palindrome using loops.

## Algorithm
1. Read a number from the user.
2. Reverse its digits using a while loop.
3. Compare the reversed number with the original number.
4. Print whether the number is a palindrome.

## Program
```python
num = int(input("Enter a number: "))
temp = num
rev = 0
while temp > 0:
    digit = temp % 10
    rev = rev * 10 + digit
    temp //= 10

if rev == num:
    print(num, "is a palindrome")
else:
    print(num, "is not a palindrome")
```

## Output
```
Enter a number: 12321
12321 is a palindrome
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
