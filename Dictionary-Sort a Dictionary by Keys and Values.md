# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program

```
d = {'banana': 'yellow', 'apple': 'red', 'cherry': 'pink'}
print("Original:", d)
print("By keys:", dict(sorted(d.items())))
print("By values:", dict(sorted(d.items(), key=lambda item: item[1])))
```
## Sample Output

<img width="1231" height="508" alt="image" src="https://github.com/user-attachments/assets/06a7ab8b-7cc7-4155-a049-afe5d916f8a7" />


## Result
Thus, the Python program to sort a dictionary by keys and by values was written and executed successfully, and the output was verified.

