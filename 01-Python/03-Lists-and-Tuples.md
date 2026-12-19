# Chapter 3: Lists & Tuples

## Table of Contents

**Part 1: Lists**
- [Introduction](#lists)
- [Accessing Elements](#accessing-list-elements)
- [Modifying Lists](#basic-operations-list-modification)
- [Slicing](#slicing-lists)
- [Functions and Methods](#list-functions-and-methods)
- [Nested Lists](#nested-lists)
- [Looping](#looping-through-lists)
- [List Comprehension](#list-comprehension)

**Part 2:** [List Practice Questions](#part-2-list-practice-questions)

**Part 3:** [Tuples](#part-3-tuples)

**Part 4:** [Tuple Practice Questions](#part-4-tuple-practice-questions)

---

# Part 1: Lists

## Lists

A list is a built-in datatype that stores a set of values. It can store elements of different types (int, float, str, etc).

A list is:
- **Ordered**
- **Mutable** (changeable)
- Allows **duplicate** elements

**Syntax:**

```python
my_list = [element1, element2, element3, ...]
```

**Example:**

```python
student = ["karan", "Delhi", 20, 99.8]
```

---

## Accessing List Elements

**Syntax:** `list_name[index]`

```python
fruits = ["apple", "banana", "grape", "guava"]
print(fruits[0])   # apple
print(fruits[3])   # guava
```

**Negative indexing:**

```python
print(fruits[-1])  # guava
print(fruits[-2])  # grape
```

---

## Basic Operations (List Modification)

### Changing a specific element

```python
fruits[1] = "orange"
print(fruits)  # ['apple', 'orange', 'grape', 'guava']
```

### Adding elements

**1. `append()`**: Adds an element to the end of the list.

```python
fruits.append("kiwi")
print(fruits)  # ['apple', 'orange', 'grape', 'guava', 'kiwi']
```

**2. `insert()`**: Inserts an element at a specific index.

```python
fruits = ["apple", "orange", "grape", "guava"]
fruits.insert(1, "kiwi")
print(fruits)  # ['apple', 'kiwi', 'orange', 'grape', 'guava']
```

### Removing elements

**1. `remove()`**: Removes the first occurrence of an element.

```python
fruits.remove("orange")
print(fruits)  # ['apple', 'kiwi', 'grape', 'guava']
```

**2. `pop()`**: Removes the element at a specific index (or the last item if no index is provided).

```python
fruits = ["apple", "kiwi", "Mango", "banana"]
fruits.pop(0)
print(fruits)  # ['kiwi', 'Mango', 'banana']
```

**3. `clear()`**: Removes all elements from the list.

```python
fruits = ["apple", "kiwi", "mango", "banana"]
fruits.clear()
print(fruits)  # []
```

**Negative indexing with `pop()`:**

```python
num = [10, 20, 30, 40]
removed = num.pop(-2)
print("Removed:", removed)       # Removed: 30
print("Updated list:", num)      # Updated list: [10, 20, 40]
```

---

## Slicing Lists

**Syntax:** `list_name[starting_idx : ending_idx]`

> The ending index is **not included** (skipped).

```python
marks = [87, 64, 33, 95, 76]
print(marks[1:4])   # [64, 33, 95]
print(marks[:4])    # same as marks[0:4]
print(marks[1:])    # same as marks[1:len(marks)]
```

**Syntax with step:** `list_name[start : stop : step]`

| Part | Meaning |
|------|---------|
| `start` | The index where slicing begins (default = 0) |
| `stop` | The index where slicing ends (not included) |
| `step` | How much the index increases after each element (default = 1) |

```python
nums = [10, 20, 30, 40, 50, 60, 70]
print(nums[0:7:2])   # [10, 30, 50, 70]
# nums[0:7:1] is the same as nums[0:7]
```

**Negative indexing slicing:**

```python
marks = [87, 64, 33, 95, 76]
#        -5  -4  -3  -2  -1
print(marks[-3:-1])  # [33, 95]
```

---

## List Functions and Methods

### Common Functions

| Function | Description |
|----------|-------------|
| `len(list)` | Returns the number of elements in the list |
| `sorted(list)` | Returns a **new** sorted list without changing the original (ascending order) |
| `sum(list)` | Returns the sum of elements in a list (for numerical lists) |

```python
numbers = [12, 5, 8, 3, 10]
print(len(numbers))      # 5
print(sorted(numbers))   # [3, 5, 8, 10, 12]
print(sum(numbers))      # 38
```

### Common Methods

| Method | Description |
|--------|-------------|
| `index(element)` | Returns the index of the first occurrence of the specified element |
| `sort()` | Sorts the list **in place** (ascending by default) |
| `reverse()` | Reverses the elements of the list **in place** |
| `count(element)` | Returns the number of occurrences of an element in the list |

```python
letters = ["a", "d", "e", "f", "c", "b"]
print(letters.index("c"))   # 4

letters.sort()
print(letters)              # ['a', 'b', 'c', 'd', 'e', 'f']

letters.reverse()
print(letters)              # ['f', 'e', 'd', 'c', 'b', 'a']

print(letters.count("a"))   # 1
```

---

## Nested Lists

Lists can contain other lists, allowing you to create nested lists. This is useful for storing matrix-like data structures.

```python
matrix = [
    [1, 2, 3],   # Row 1
    [4, 5, 6],   # Row 2
    [7, 8, 9],   # Row 3
]

print(matrix[0])      # [1, 2, 3]
print(matrix[1][1])   # 5
print(matrix[2][0])   # 7
print(matrix[0][2])   # 3
print(matrix[2][2])   # 9
```

**2D example:**

```python
m = [[1, 2], [3, 4]]
print(m[0][1])   # 2
```

---

## Looping Through Lists

A `for` loop is the most common way to iterate through items in a list.

**Example: Sum of all numbers in a list**

```python
numbers = [10, 20, 30, 40, 50]
total = 0
for num in numbers:
    total += num
print("Total sum:", total)   # Total sum: 150
```

**Example: Doubling each number in a list**

```python
numbers = [1, 2, 3, 4, 5]
doubled = []
for num in numbers:
    doubled.append(num * 2)
print("Doubled list:", doubled)   # Doubled list: [2, 4, 6, 8, 10]
```

**Example: Printing food items**

```python
foods = ["Dosa", "Idli", "Sambar", "chutney"]
for food in foods:
    print(f"I like {food}")
```

Output:

```
I like Dosa
I like Idli
I like Sambar
I like chutney
```

---

## List Comprehension

**Syntax:**

```python
new_list = [expression for item in iterable if condition]
```

**Example: Squaring numbers in a list**

```python
numbers = [1, 2, 3, 4, 5]
squares = [num ** 2 for num in numbers]
print(squares)   # [1, 4, 9, 16, 25]
```

**Example: Filtering even numbers**

```python
numbers = [1, 2, 3, 4, 5, 6]
even_numbers = [num for num in numbers if num % 2 == 0]
print(even_numbers)   # [2, 4, 6]
```

**Example: Uppercasing Kannada words**

```python
words = ["Amma", "Appa", "Anna", "Akka"]
uppercased_words = [word.upper() for word in words]
print(uppercased_words)   # ['AMMA', 'APPA', 'ANNA', 'AKKA']
```

---

# Part 2: List Practice Questions

### Q1. Reverse and sort a list

Create a list of numbers and:
- Sort it in descending order.
- Reverse the sorted list and print it.

```python
nums = [10, 5, 20, 15, 30]
nums.sort(reverse=True)
print(nums)       # [30, 20, 15, 10, 5]

nums.reverse()
print(nums)       # [5, 10, 15, 20, 30]
```

> **Note:** `print(nums.sort(reverse=True))` and `print(nums.reverse())` print `None`, because both methods work in place and return nothing.

**OR**

```python
nums = [10, 20, 30]
print(nums[::-1])   # [30, 20, 10]
print(nums)         # [10, 20, 30]  (original is unchanged)
```

---

### Q2. Add and remove items

Create a list of 5 items. Add a new item to the end of the list and another at the second position. Remove the third item from the list. Print the list after each operation.

```python
items = ["a", "b", "c", "d", "e", "f"]

items.append("g")
print("after adding at the end:", items)
# ['a', 'b', 'c', 'd', 'e', 'f', 'g']

items.insert(1, "h")
print("after inserting at 2nd position:", items)
# ['a', 'h', 'b', 'c', 'd', 'e', 'f', 'g']

items.pop(2)
print("after removing 3rd item:", items)
# ['a', 'h', 'c', 'd', 'e', 'f', 'g']
```

---

### Q3. Favourite movies

WAP to ask the user to enter names of their 3 favourite movies and store them in a list.

```python
movies = []
mov1 = input("enter 1st movie : ")
mov2 = input("enter 2nd movie : ")
mov3 = input("enter 3rd movie : ")

movies.append(mov1)
movies.append(mov2)
movies.append(mov3)
print(movies)
```

Sample run:

```
enter 1st movie : Interstellar
enter 2nd movie : Shutter island
enter 3rd movie : Parasite
['Interstellar', 'Shutter island', 'Parasite']
```

**OR** (reusing one variable)

```python
movies = []
mov = input("enter 1st movie : ")
movies.append(mov)
mov = input("enter 2nd movie : ")
movies.append(mov)
mov = input("enter 3rd movie : ")
movies.append(mov)
print(movies)
```

**OR** (directly inside `append`)

```python
movies = []
movies.append(input("enter 1st movie : "))
movies.append(input("enter 2nd movie : "))
movies.append(input("enter 3rd movie : "))
print(movies)
```

---

### Q4. Palindrome list

WAP to check if a list contains a palindrome of elements. *(Hint: use the `copy()` method)*

**Palindrome list examples:** `[1, 2, 3, 2, 1]`, `[1, "abc", "abc", 1]`

**Dry run:**

| List | Copy | Reverse | Result |
|------|------|---------|--------|
| `[1, 2, 3]` | `[1, 2, 3]` | `[3, 2, 1]` | Not a palindrome |
| `[1, 2, 1]` | `[1, 2, 1]` | `[1, 2, 1]` | Palindrome |

We check whether the original and the reversed copy are the same. If they are, it's a palindrome.

```python
list1 = [1, 2, 1]
copy_list1 = list1.copy()
copy_list1.reverse()

if copy_list1 == list1:
    print("palindrome")
else:
    print("NOT palindrome")
```

Output:

```
palindrome
```

---

### Q5. Squares of even numbers

Write a program to print the squares of even numbers between 1 and 10 using list comprehension.

```python
squares = [num ** 2 for num in range(1, 11) if num % 2 == 0]
print("Squares of even numbers from 1 to 10:", squares)
# Squares of even numbers from 1 to 10: [4, 16, 36, 64, 100]
```

For odd numbers, use the condition `if num % 2 != 0`.

---

### Q6. Second character of each name

WAP to print the second character of each name in a list.

```python
l = ["Chandan", "Ranbir", "Suma"]
cl = [x[1] for x in l]   # x[1] is the index
print(cl)                # ['h', 'a', 'u']
```

---

### Q7. Length of each name

WAP to print the number of characters in each name present in a list.

```python
names = ["Anand", "Gitanjali", "krish"]
d = {name: len(name) for name in names}
print(d)   # {'Anand': 5, 'Gitanjali': 9, 'krish': 5}
```

---

### Q8. Take a list of numbers as input

WAP to take some numbers as input from the user and store them in a list.

**Attempt 1:** plain `input()`

```python
x = input("Enter list of integers: ")
print(x)
# Enter list of integers: 1 23 54 20
# 1 23 54 20  -> but it is a string, we want int
```

**Attempt 2:** using `split()`

```python
x = input("Enter list of integers: ")
print(x.split())
# Enter list of integers: 1 2 32 45
# ['1', '2', '32', '45']  -> still strings, we want int
```

**Attempt 3:** `split()` directly on input

```python
x = input("Enter list of integers: ").split()
print(x)
# Enter list of integers: 1 2 3 4 5
# ['1', '2', '3', '4', '5']  -> still strings, not int
```

**Attempt 4:** convert each item with `int()` (correct)

```python
x = input("Enter list of integers: ").split()
l = [int(num) for num in x]
print(l)
# Enter list of integers: 1 2 3
# [1, 2, 3]
```

**OR** in one line:

```python
l = [int(num) for num in input("Enter list of integers: ").split()]
print(l)
# Enter list of integers: 10 20 30 40
# [10, 20, 30, 40]
```

---

# Part 3: Tuples

## Tuples

A tuple is a built-in datatype that lets us create an **immutable** (unchangeable) sequence of values.

A tuple is similar to a list, but once a tuple is created, you cannot modify it. Tuples are often used to group related data together.

**Syntax:**

```python
my_tuple = (element1, element2, element3, ...)
```

**Example:**

```python
tup = (2, 1, 3, 4)
print(type(tup))   # <class 'tuple'>
print(tup[0])      # 2
```

But trying to change an element gives an error:

```python
tup[0] = 5   # TypeError: 'tuple' object does not support item assignment
```

**Reason:** Tuples are immutable.

---

## Empty and Single-Element Tuples

Creating a tuple with no element or a single element is valid in Python.

```python
tup = ()            # empty tuple
tup = ("apple",)    # single-element tuple
```

> **Note:** For a single-element tuple, the **comma is important**. Without it, Python assumes the value is just an int, float, etc. and not a tuple. So always write `("ele",)`.

```python
tup = (1,)
print(type(tup))   # <class 'tuple'>

# but,
tup = (1)
print(type(tup))   # <class 'int'>
```

> **Note:** For a multiple-element tuple, adding a comma after the last element is optional and generally not done. So `tup = (1, 2, 3, 4)` is valid.

---

## Accessing Tuple Elements

```python
fruits = ("apple", "banana", "cherry", "date")
print(fruits[0])    # apple
print(fruits[-1])   # date  (negative indexing)
```

---

## Slicing in Tuples

```python
tup = (1, 2, 3, 4)
print(tup[1:3])   # (2, 3)
```

---

## Tuple Operations

### 1. Concatenation

Combine two or more tuples using the `+` operator.

```python
tuple1 = (1, 2, 3)
tuple2 = (4, 5, 6)
combined_tuple = tuple1 + tuple2
print(combined_tuple)   # (1, 2, 3, 4, 5, 6)
```

### 2. Repetition

Repeat a tuple multiple times using the `*` operator.

```python
repeated_tuple = (1, 2) * 3
print(repeated_tuple)   # (1, 2, 1, 2, 1, 2)
```

### 3. Checking Membership

Check if an item exists in a tuple using the `in` operator.

```python
Tup = (10, 20, 30, 40, 50)
print(20 in Tup)         # True
print(100 not in Tup)    # True
print(25 in Tup)         # False
```

---

## Tuple Methods

| Method | Description |
|--------|-------------|
| `index()` | Returns the index of the first occurrence of an element |
| `count()` | Returns the number of times an element appears in the tuple |

```python
tup = (2, 4, 3, 1)
print(tup.index(4))        # 1

my_tuple = (1, 2, 3, 1, 1)
print(my_tuple.count(1))   # 3
```

---

# Part 4: Tuple Practice Questions

### Q1. Count the "A" grades

WAP to count the number of students with the "A" grade in the following tuple: `("C", "D", "A", "B", "B", "A")`. Store the values in a list and sort them from "A" to "D".

```python
grade_tuple = ("C", "D", "A", "A", "B", "B")
print(grade_tuple.count("A"))   # 2

grade_list = list(grade_tuple)
print(grade_list)               # ['C', 'D', 'A', 'A', 'B', 'B']

grade_list.sort()
print(grade_list)               # ['A', 'A', 'B', 'B', 'C', 'D']
```