# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter 'e'**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Start the program.
2. Import the `re` module.
3. Initialize an empty list `l1` to store the filtered words.
4. Define the list `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`.
5. Iterate through each word in the list.
6. Use `re.search(r"e", i)` to check whether the word contains the letter 'e'.
7. If the letter is not found, append the word to `l1`.
8. Display the filtered list.
9. Stop the program.

## 🧾 Program
```python
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print("Words without the letter 'e':", l1)
```

## 📤 Output
```text
Words without the letter 'e': ['goal', 'sit']
```

## ✅ Result
Thus, the Python program to filter words that do not contain the letter 'e' using regular expressions was executed successfully.
