# 🔺 Looping(Patterns)-Pascal's Triangle Generator in Python

This project demonstrates a simple Python program to generate **Pascal’s Triangle**, where the number of rows is provided by the user.

---

## 🎯 Aim

To write a Python program that generates **Pascal's Triangle** using numbers. The number of rows is accepted from the user.

---

## 🧠 Algorithm

1. Start the program.
2. Input the number of rows from the user.
3. Loop from 0 to the number of rows.
4. For each row:
   - Print appropriate spaces to shape the triangle.
   - Compute values using the formula:  
     \[
     C(n, k) = \frac{n!}{k!(n-k)!}
     \]
5. Print all rows of Pascal’s Triangle.
6. End the program.

---

## 🧪 Program
```
n = int(input())
for i in range(n):
    print(" " * (n - i), end="")
    for j in range(i + 1):
        val = 1
        for k in range(j):
            val = val * (i - k) // (k + 1)
        print(val, end=" ")
    print()
```

## Sample Output
<img width="663" height="197" alt="Screenshot 2026-12-20 165441" src="https://github.com/user-attachments/assets/b242ed7c-016d-4a83-9608-e0543ca368b0" />


## Result
Thus,the given program is executed Successfully.

