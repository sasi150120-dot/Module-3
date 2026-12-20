# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```
import re

a = ["apple", "banana", "cherry", "mango", "grape"]

result = []

for i in a:
    if not re.search("e", i):
        result.append(i)

print("Filtered List:", result)
```

## Output
```
Filtered List: ['banana', 'mango']
```
## Result
Thus, the Python program to filter list elements that do not contain the letter 'e' using regular expressions was successfully executed.
