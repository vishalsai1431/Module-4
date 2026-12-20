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
~~~
file = open("story.txt", "r")

count = 0

for line in file:
    if not line.startswith('T'):
        count = count + 1

print("Number of lines:", count)

file.close()
~~~

## Output
<img width="241" height="227" alt="Screenshot 2026-12-20 195227" src="https://github.com/user-attachments/assets/5d4478ab-2b83-4201-9d74-5ae597a5373f" />


## Result
Thus, the Python program to count the number of lines that do not start with the alphabet 'T' was executed successfully.
