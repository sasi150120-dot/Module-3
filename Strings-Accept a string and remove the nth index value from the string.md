# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```
s = input("Enter a string: ")
i = int(input("Enter index: "))

if 0 <= i < len(s):
    result = s[:i] + s[i+1:]
    print("Modified String:", result)
else:
    print("Invalid Index")
```

## Output
```
Enter a string: Python
Enter index: 2
Modified String: Pyhon
```

## Result
Thus, the Python program to remove a character from a string at a specified index was successfully executed.
