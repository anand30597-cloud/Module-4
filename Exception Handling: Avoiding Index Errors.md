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
# Define a dictionary with key-value pairs
my_dict = {"banana": "yellow", "apple": "red", "grape": "purple", "kiwi": "green"}

# Sort by Keys (alphabetically)
sorted_by_keys = dict(sorted(my_dict.items()))

# Sort by Values (alphabetically)
sorted_by_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

# Display the original and sorted dictionaries
print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sorted_by_keys)
print("Sorted by Values:", sorted_by_values)
```
## Output
```
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'kiwi': 'green'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'grape': 'purple', 'kiwi': 'green'}
Sorted by Values: {'kiwi': 'green', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```
## Result
Successfully Solved
