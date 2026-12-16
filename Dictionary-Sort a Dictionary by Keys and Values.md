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
def merge(d1, d2):
  merged_dict = {**d1, **d2}
  return merged_dict


# Define two dictionaries with some key-value pairs
dict1 = {"a": 1, "b": 2, "c": 3}
dict2 = {"c": 30, "d": 4, "e": 5}

# Call the merge() function and print the merged dictionary
result = merge(dict1, dict2)
print("Merged Dictionary:", result)
```
## Sample Output
```
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'grape': 'purple', 'kiwi': 'green'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'grape': 'purple', 'kiwi': 'green'}
Sorted by Values: {'kiwi': 'green', 'grape': 'purple', 'apple': 'red', 'banana': 'yellow'}
```
## Result
Successfully Solved
