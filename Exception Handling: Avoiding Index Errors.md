# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program

```
list1 = [1, 2, 3, 4, 5]
try:
    print(list1[5])
except IndexError:
    print("You're out of list range")

```

## Output


<img width="1200" height="492" alt="image" src="https://github.com/user-attachments/assets/58d16e05-137e-47f1-a75e-1b4f6270ee1b" />


## Result
Thus, the Python program to handle an IndexError when accessing an element beyond the range of a list was written and executed successfully, and the output was verified.
