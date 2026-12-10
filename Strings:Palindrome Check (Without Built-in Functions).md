# Strings – Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Start the program.
2. Assign the string `"google"` to a variable named `word`.
3. Reverse the string using slicing (`[::-1]`).
4. Compare the original string with the reversed string.
5. If both strings are equal, display that the string is a palindrome.
6. Otherwise, display that the string is not a palindrome.
7. Stop the program.

## 🧾 Program
```python
word = "google"
reverse_word = word[::-1]

print("Original string:", word)
print("Reversed string:", reverse_word)

if word == reverse_word:
    print("The string is a palindrome.")
else:
    print("The string is not a palindrome.")
```

## 📤 Output
```text
Original string: google
Reversed string: elgoog
The string is not a palindrome.
```

## ✅ Result
Thus, the Python program to check whether the string "google" is a palindrome by comparing it with its reversed form was executed successfully.
