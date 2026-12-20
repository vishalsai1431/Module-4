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
~~~
my_dict = {'b': 3, 'a': 2, 'd': 1, 'c': 4}

sort_keys = dict(sorted(my_dict.items()))

sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sort_keys)
print("Sorted by Values:", sort_values)
~~~


## Sample Output
<img width="577" height="110" alt="Screenshot 2026-12-20 194953" src="https://github.com/user-attachments/assets/5dddb23b-38de-4149-af89-8a51c3315ffc" />

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully.
