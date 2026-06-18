# 🐍 Python Notes

> Handwritten notes digitized and organized — covers core Python from data types to OOP.

---

## 📚 Table of Contents

1. [Data Types](#1-data-types)
2. [Built-in Functions](#2-built-in-functions)
3. [Flow Control](#3-flow-control)
4. [Functions](#4-functions)
5. [Exception Handling](#5-exception-handling)
6. [Lists](#6-lists)
7. [Dictionaries](#7-dictionaries)
8. [String Manipulation](#8-string-manipulation)
9. [Files & the File System](#9-files--the-file-system)
10. [OOP — Classes & Objects](#10-oop--classes--objects)
11. [Modules & Standard Library](#11-modules--standard-library)
12. [Important Programs](#12-important-programs)

---

## 1. Data Types

| Type | Description | Example |
|------|-------------|---------|
| `int` | Whole numbers | `-1, 0, 1, 3, 6` |
| `float` | Decimal numbers | `3.14` |
| `str` | Text, surrounded by quotes | `'hello'` |
| `bool` | Boolean | `True` or `False` |

### String Operations
- **Concatenation** — `+` joins two strings: `'Alice' + 'Bob'` → `'AliceBob'`
- **Replication** — `*` repeats a string: `'Alice' * 3` → `'AliceAliceAlice'`
- Mixing types with `+` causes a `TypeError`. Use `str()` to convert first.

---

## 2. Built-in Functions

| Function | Purpose |
|----------|---------|
| `print()` | Displays value to the screen |
| `input()` | Waits for keyboard input; always returns a string |
| `len()` | Returns count of characters (string) or items (list) |
| `str() / int() / float()` | Type conversion |

---

## 3. Flow Control

### if / elif / else
```python
if name == 'Alice':
    print('Hi, Alice')
elif age < 12:
    print('You are not Alice, kiddo.')
else:
    print('Hello, stranger.')
```
- Condition evaluates to `True` or `False`
- `elif` — checked only when all previous conditions were false
- `else` — runs when no condition matched

### while Loop
```python
spam = 0
while spam < 5:
    print('Hello, world')
    spam = spam + 1
```
- Block executes as long as condition is `True`
- `break` — immediately exits the loop
- `continue` — jumps back to the top and re-evaluates

### for Loop + range()
```python
for i in range(5):
    print('Jimmy ' + str(i + 1) + ' times')
```
- `range(start, stop, step)` — full form
- Runs the block a fixed number of times

---

## 4. Functions

### Defining & Calling
```python
def myFunction():
    print('Hello from a function')

def add(a, b):
    # returns the sum of a and b
    return a + b
```
- Defined with `def`; only runs when called
- Arguments are values passed in; parameters receive them
- `return` ends the function and sends a value back
- A bare `return` (or no return) gives `None`

### Scope
| Rule | Behaviour |
|------|-----------|
| Variable used in global scope | Always global |
| `global` statement inside function | Global |
| Variable used in assignment inside function | Local |
| Variable used but not assigned inside function | Global |

```python
# Modifying a global from inside a function
def spam():
    global eggs
    eggs = 'spam'
```

- **Local scope** — created when a function is called; destroyed when it returns
- **Global scope** — exists from program start; only one global scope exists

---

## 5. Exception Handling

```python
def spam(divideBy):
    try:
        return 42 / divideBy
    except ZeroDivisionError:
        print('Error: Invalid argument.')
```

- An exception is a Python object representing an error
- Unhandled exception → program crashes
- Error types: `SyntaxError` (invalid code) and runtime **Exceptions** (e.g. `ZeroDivisionError`)
- `try` block runs first; on exception Python jumps to the matching `except` block

---

## 6. Lists

### Basics
```python
spam = ['cat', 'bat', 'rat', 'dog']
spam[0]       # → 'cat'
spam[0:3]     # → ['cat', 'bat', 'rat']
del spam[2]   # removes 'rat'
```

### Key Methods

| Method | Description |
|--------|-------------|
| `append(x)` | Adds `x` to the end |
| `insert(i, x)` | Inserts `x` at index `i` |
| `remove(x)` | Removes first occurrence of `x` |
| `index(x)` | Returns index of `x` |
| `sort()` | Sorts the list in place |

### Mutable vs Immutable
| Type | Mutable? |
|------|----------|
| `list` | ✅ Yes — values can be added, changed, removed |
| `str` | ❌ No — use slicing + concatenation to build a new string |
| `tuple` | ❌ No — like a list but written with `()` |

### References & Copying
```python
import copy
cheese = copy.copy(spam)      # shallow copy
cheese = copy.deepcopy(spam)  # deep (fully independent) copy
```
> Assigning a list to a variable copies the **reference**, not the list itself.

---

## 7. Dictionaries

```python
myFruit = {'size': 'round', 'color': 'green', 'taste': 'sweet'}
```

### Key Methods

| Method | Description |
|--------|-------------|
| `keys()` | View of all keys (insertion order) |
| `values()` | View of all values |
| `items()` | View of `(key, value)` tuples |
| `get(key, fallback)` | Returns value or fallback if key missing |
| `setdefault(key, val)` | Inserts key with val if absent; returns value |

### Iterating
```python
for k, v in spam.items():
    print(k, v)
```

---

## 8. String Manipulation

### Escape Characters
| Sequence | Meaning |
|----------|---------|
| `\'` | Single quote |
| `\"` | Double quote |
| `\t` | Tab |
| `\n` | Newline |
| `\\` | Backslash |

### Useful Methods
```python
spam = 'Hello World'
spam.upper()        # 'HELLO WORLD'
spam.lower()        # 'hello world'
spam.isupper()      # False
spam.split()        # ['Hello', 'World']
', '.join(['cats', 'rats', 'bats'])  # 'cats, rats, bats'
spam.strip()        # removes whitespace from both ends
spam.ljust(20, '-') # left-justify with padding
```

### Boolean String Checks
| Method | Returns `True` if… |
|--------|---------------------|
| `isalpha()` | Only letters, not blank |
| `isalnum()` | Only letters and numbers, not blank |
| `isdecimal()` | Only numeric characters, not blank |
| `isspace()` | Only spaces/tabs/newlines, not blank |
| `istitle()` | Title case (uppercase start, lowercase rest) |

### Useful Modules
- `pyperclip` — `copy()` and `paste()` to/from clipboard
- `pprint` — pretty-print nested data structures

---

## 9. Files & the File System

### Paths
```python
import os
os.getcwd()                     # current working directory
os.chdir('C:\\Windows\\System32')
os.path.join('bacon', 'eggs')   # builds path safely
```

| Path type | Description | Example |
|-----------|-------------|---------|
| Absolute | From root | `C:\Users\Username\file.txt` |
| Relative | From cwd | `.\subfolder\file.txt` |

### Reading & Writing Files
```python
with open('example.txt', 'r') as file:
    lines = file.readlines()
    print('First line:', lines[0])
```
Modes: `'r'` read, `'w'` write (overwrites), `'a'` append

### shutil Module
```python
import shutil
shutil.copy('src.txt', 'dst/')       # copy file
shutil.move('bacon.txt', 'C:\\eggs') # move/rename
shutil.rmtree(path)                  # delete folder + all contents
```

### Safe Deletion
```python
import send2trash
send2trash.send2trash('bacon.txt')   # moves to recycle bin
```

### Zip Files
```python
import zipfile

# Read
with zipfile.ZipFile('archive.zip', 'r') as z:
    print(z.namelist())
    z.extractall('extracted_files')

# Create
with zipfile.ZipFile('my_archive.zip', 'w') as z:
    z.write('file1.txt')
    z.write('file2.txt')
```

---

## 10. OOP — Classes & Objects

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
        self.height = None

    def say_hello(self):
        print(f'Hello, my name is {self.name} and I am {self.age} years old')

    def __str__(self):
        return f'{self.name}, age {self.age}'

p1 = Person('Alice', 25)
p1.say_hello()
```

| Concept | Description |
|---------|-------------|
| **Class** | Blueprint for objects |
| **Object / Instance** | A concrete example of a class |
| **`__init__`** | Constructor; runs automatically on instantiation |
| **Attribute** | Value stored on an object (`self.attr = val`) |
| **Method** | Function inside a class; first param is always `self` |
| **`__str__`** | Returns a string representation of the object |

### Pure Functions vs Modifiers
- **Pure function** — creates and returns a new object; doesn't modify arguments
- **Modifier** — changes the object passed as a parameter

---

## 11. Modules & Standard Library

```python
import random
import os, sys, math
from collections import Counter
```

| Module | Key usage |
|--------|-----------|
| `random` | `randint(a, b)` — random integer between a and b |
| `os` | File system ops, path manipulation |
| `shutil` | High-level file ops (copy, move, delete) |
| `zipfile` | Read and write zip archives |
| `copy` | `copy()` shallow, `deepcopy()` deep copy |
| `collections.Counter` | Count item occurrences; `most_common(n)` |

---

## 12. Important Programs

### Tic-Tac-Toe Board Printer
Uses a dictionary with keys like `top-L`, `mid-M`, `low-R` to store board state and prints a formatted grid.

### Reverse Words in a String
```python
def reverse_words(input_string):
    words = input_string.split()
    reversed_words = [word[::-1] for word in words]
    return ' '.join(reversed_words)

# 'hello how are you' → 'olleh woh era uoy'
```

### Word Frequency Counter
```python
from collections import Counter

def count_word_frequency(file_name):
    with open(file_name, 'r') as file:
        words = Counter(file.read().split())
    for word, frequency in words.most_common(10):
        print(f'Word: {word}  Frequency: {frequency}')
```

### Celsius to Fahrenheit
```python
celsius = float(input('Temperature in degree Celsius: '))
fahrenheit = (celsius * 1.8) + 32
print(f'{celsius} Celsius = {fahrenheit} Fahrenheit')
```

### Factorial & Binomial Coefficient
```python
def factorial(n):
    return 1 if n == 0 else n * factorial(n - 1)

def binomial_coefficient(n, r):
    if r > n:
        return 'Error: r must be <= n'
    return factorial(n) // (factorial(r) * factorial(n - r))
```

### Class Student — Score Card
```python
class Student:
    def __init__(self, name, usn):
        self.name = name
        self.usn = usn
        self.marks = []

    def get_marks(self):
        for i in range(3):
            m = int(input(f'Enter marks for subject {i+1}: '))
            self.marks.append(m)

    def display_score_card(self):
        total_percentage = sum(self.marks) / len(self.marks)
        print(f'\n--- Score Card ---')
        print(f'NAME: {self.name}  |  USN: {self.usn}')
        print(f'MARKS: {self.marks}  |  TOTAL %: {total_percentage:.2f}')
```

### DivExp — Division with Exception Handling
```python
def DivExp(a, b):
    assert a > 0, 'a must be greater than zero'
    if b == 0:
        raise ZeroDivisionError('b cannot be zero')
    return a / b
```

### Traverse Current Working Directory
```python
import os
for folderName, subfolders, filenames in os.walk('C:\\delicious'):
    print(f'The current folder is: {folderName}')
    for subfolder in subfolders:
        print(f'  SUBFOLDER OF {folderName}: {subfolder}')
    for filename in filenames:
        print(f'  FILE INSIDE {folderName}: {filename}')
```

---

*Notes based on handwritten Python study material — topics aligned with "Automate the Boring Stuff with Python" curriculum.*
