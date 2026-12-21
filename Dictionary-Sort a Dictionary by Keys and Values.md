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

my_dict = {'banana': 3, 'apple': 1, 'cherry': 2}

print("Original Dictionary:", my_dict)

# Sort dictionary by keys
sorted_keys = dict(sorted(my_dict.items()))
print("Dictionary sorted by keys:", sorted_keys)

# Sort dictionary by values
sorted_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))
print("Dictionary sorted by values:", sorted_values)
```

## Sample Output
<img width="636" height="133" alt="image" src="https://github.com/user-attachments/assets/152101a2-a0dd-4c5c-8e76-d7f6a8800518" />


## Result

Thus, the Python program to sort a dictionary alphabetically by keys and in ascending order by values was successfully executed.
