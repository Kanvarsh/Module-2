# Looping (Patterns) - Pascal's Triangle Generator in Python

## Aim
To write a Python program that generates Pascal's Triangle for a given number of rows using loops.

## Algorithm
1. Read the number of rows from the user.
2. Build each row starting with 1; compute each next value from the previous one using the binomial relation.
3. Store all rows in a list.
4. Print the rows with leading spaces so the triangle is centred.

## Program
```python
rows = int(input("Enter the number of rows: "))
triangle = []
for r in range(rows):
    row = [1]
    for c in range(1, r + 1):
        row.append(row[-1] * (r - c + 1) // c)
    triangle.append(row)

for r in range(rows):
    print(" " * (rows - r - 1) + " ".join(str(v) for v in triangle[r]))
```

## Output
```
Enter the number of rows: 5
    1
   1 1
  1 2 1
 1 3 3 1
1 4 6 4 1
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
