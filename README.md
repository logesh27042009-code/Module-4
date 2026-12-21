## LOGESH S (26019507)

# 1. Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```py
dict1 = {'a': 10, 'b': 20, 'c': 30}
dict2 = {'c': 40, 'd': 50}


def merge(d1, d2):
    return {**d1, **d2}


result = merge(dict1, dict2)
print(result)
```

## Output
```
{'a': 10, 'b': 20, 'c': 40, 'd': 50}
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that merges two dictionaries using the `**` unpacking operator. The value of the common key `'c'` from `dict2` overwrites the one from `dict1`.


# 2. Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the **area of a circle** based on the radius provided by the user. This program uses a class named `cse` and a method `mech` to perform the calculation.

## 🧠 Algorithm
1. **Get user input**: Take the radius of the circle as input from the user.
2. **Define the class**: Create a class named `cse`.
3. **Define the method**: Inside the class, define the method `mech` to calculate the area of the circle using the formula: Area = π × r².
4. **Execute the program**: Create an object of the class and call the method with the radius value.

## 🧾 Program
```py
import math

r = float(input())


class cse:
    def mech(self, radius):
        return math.pi * radius ** 2


obj = cse()
print(round(obj.mech(r), 2))
```

## Output
Sample run:
```
5
78.54
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that uses a class `cse` and its method `mech` to calculate the **area of a circle**.


# 3. Dictionary: Sort a Dictionary by Keys and Values

## 🎯 Aim
To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

## 🧠 Algorithm
1. Start the program.
2. Define a dictionary with key-value pairs.
3. Sort by keys:
   - Use `sorted(dictionary.items())`.
   - Convert the result to a dictionary using `dict()`.
4. Sort by values:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`.
   - Convert the result to a dictionary using `dict()`.
5. Display the original and sorted dictionaries.
6. End the program.

## 🧪 Program
```py
data = {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red', 'mango': 'orange'}

# Sort by keys
sorted_by_keys = dict(sorted(data.items()))

# Sort by values
sorted_by_values = dict(sorted(data.items(), key=lambda item: item[1]))

print("Original dictionary:", data)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```

## Sample Output
```
Original dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red', 'mango': 'orange'}
Sorted by keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'dark red', 'mango': 'orange'}
Sorted by values: {'cherry': 'dark red', 'mango': 'orange', 'apple': 'red', 'banana': 'yellow'}
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that sorts a dictionary alphabetically by its **keys** and by its **values**.


# 4. Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
```py
list1 = [1, 2, 3, 4]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
```

## Output
```
You're out of list range
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that uses a **try-except** block to handle an `IndexError` and print a custom message instead of crashing.


# 5. File Handling in Python: Count Lines Not Starting with 'T'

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
```py
count = 0

with open("story.txt", "r") as f:
    for line in f:
        if not line.startswith("T"):
            count += 1

print(count)
```

## Output
Sample `story.txt`:
```
The sun rose early.
a bird sang nearby.
Then the village woke up.
Everyone went to work.
it was a calm day.
```

Output:
```
2
```
<!-- Replace with your output screenshot: <img width="300" alt="image" src="IMAGE_URL" /> -->

## Result
Successfully wrote a Python program that reads the file `story.txt` and counts the lines that do not start with `'T'`.
