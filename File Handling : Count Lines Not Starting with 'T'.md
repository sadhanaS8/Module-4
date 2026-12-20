# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program

```
from pathlib import Path

file_path = Path("story.txt")

if not file_path.exists():
    file_path.write_text(
        "The sun rose.\nBirds began to sing.\nThen we woke up.\nIt was a good day.\n",
        encoding="utf-8",
    )

count = 0
with file_path.open("r", encoding="utf-8") as f:
    for line in f:
        if line.strip() and not line.lstrip().startswith("T"):
            count += 1

```
## Output
<img width="432" height="185" alt="Screenshot 2026-12-20 185612" src="https://github.com/user-attachments/assets/19f29052-f7ed-457f-b237-cabf202babc6" />


## Result
Thus, the Python program to count the number of lines in story.txt that do not start with 'T' was written and executed successfully, and the output was verified.
