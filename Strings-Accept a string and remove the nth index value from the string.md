# Module-3
# 🧹 Strings – Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Start the program.
2. Define a function named `remove` that accepts a string and an index `n`.
3. Initialize an empty string `a` to store the modified string.
4. Iterate over each index of the input string using a `for` loop.
5. If the current index `i` is not equal to `n`, append the character at index `i` to `a`.
6. Return the modified string.
7. Read a string and the index to remove from the user.
8. Check that the index is valid, call the function, and display the result.
9. Stop the program.

## 💻 Program
```python
def remove(string, n):
    a = ""

    for i in range(len(string)):
        if i != n:
            a += string[i]

    return a


string = input("Enter a string: ")
n = int(input("Enter the index to remove: "))

if 0 <= n < len(string):
    print("String after removing the character:", remove(string, n))
else:
    print("Invalid index.")
```

## 📤 Output
```text
Enter a string: Python
Enter the index to remove: 2
String after removing the character: Pyhon
```

## ✅ Result
Thus, the Python program to remove a character at the specified index from a string using a user-defined function was executed successfully.
