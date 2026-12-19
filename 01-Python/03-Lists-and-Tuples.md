# ch-3 Lists & Tuples

# #####################################################
# PART 1: LISTS (ALL TOPICS)
# #####################################################

# =====================================================
# Lists
# =====================================================
# A list is a built-in datatype that stores a set of values. It can store
# elements of different types (int, float, str, etc).
# A list is ordered, mutable (changeable) and allows duplicate elements.

# Syntax:
# my_list = [element1, element2, element3, ....]
# Eg:
student = ["karan", "Delhi", 20, 99.8]

# -----------------------------------------------------
# Accessing List Elements : list_name[index]
# -----------------------------------------------------
fruits = ["apple", "banana", "grape", "guava"]
print(fruits[0])   # apple
print(fruits[3])   # guava

# Negative indexing:
print(fruits[-1])  # guava
print(fruits[-2])  # grape

# -----------------------------------------------------
# Basic operations of list modification/manipulation
# -----------------------------------------------------
# * Changing a specific element:
fruits[1] = "orange"
print(fruits)  # ['apple', 'orange', 'grape', 'guava']

# * Adding elements:
# 1. append(): Adds an element to the end of the list.
fruits.append("kiwi")
print(fruits)  # ['apple', 'orange', 'grape', 'guava', 'kiwi']

# 2. insert(): Insert an element at a specific index.
fruits = ["apple", "orange", "grape", "guava"]
fruits.insert(1, "kiwi")
print(fruits)  # ['apple', 'kiwi', 'orange', 'grape', 'guava']

# * Removing elements:
# 1. remove(): Removes the first occurrence of an element.
fruits.remove("orange")
print(fruits)  # ['apple', 'kiwi', 'grape', 'guava']

# 2. pop(): Removes the element at a specific index
#    (or the last item if no index is provided).
fruits = ["apple", "kiwi", "Mango", "banana"]
fruits.pop(0)
print(fruits)  # ['kiwi', 'Mango', 'banana']

# 3. clear(): Removes all elements from the list.
fruits = ["apple", "kiwi", "mango", "banana"]
fruits.clear()
print(fruits)  # []

# Negative indexing with pop
num = [10, 20, 30, 40]
removed = num.pop(-2)
print("Removed:", removed)       # Removed: 30
print("Updated list:", num)      # Updated list: [10, 20, 40]

# -----------------------------------------------------
# Slicing lists
# -----------------------------------------------------
# Syntax: list_name[starting_idx : ending_idx]
# # ending idx is not included or skipped.
marks = [87, 64, 33, 95, 76]
print(marks[1:4])    # [64, 33, 95]
print(marks[:4])     # same as marks[0:4]
print(marks[1:])     # same as marks[1:len(marks)]

# Syntax: list_name[start : stop : step]
# where,
# start -> the index where slicing begins (default = 0)
# stop  -> the index where slicing ends (not included)
# step  -> how much the index increases after each element (default = 1)
nums = [10, 20, 30, 40, 50, 60, 70]
print(nums[0:7:2])   # [10, 30, 50, 70]
# print(nums[0:7:1]) is same as print(nums[0:7])

# Negative indexing slicing
marks = [87, 64, 33, 95, 76]
#         -5  -4  -3  -2  -1
print(marks[-3:-1])  # [33, 95]

# =====================================================
# List Functions and Methods
# =====================================================
# * List Common Functions:
# 1. len(list)    : Returns the number of elements in the list.
# 2. sorted(list) : Returns a new sorted list without changing the
#                   original list. [arranged in ascending order]
# 3. sum(list)    : Returns the sum of elements in a list (for numerical lists).

numbers = [12, 5, 8, 3, 10]
print(len(numbers))      # 5
print(sorted(numbers))   # [3, 5, 8, 10, 12]
print(sum(numbers))      # 38

# * Common Methods in list:
# 1. index(element): Returns the index of the first occurrence of the specified element.
# 2. sort()   : Sorts the list in place (ascending by default).
# 3. reverse(): Reverses the elements of the list in place.
# 4. count(element): Returns the number of occurrences of an element in the list.

letters = ["a", "d", "e", "f", "c", "b"]
print(letters.index("c"))   # 4
letters.sort()
print(letters)              # ['a', 'b', 'c', 'd', 'e', 'f']
letters.reverse()
print(letters)              # ['f', 'e', 'd', 'c', 'b', 'a']
print(letters.count("a"))   # 1

# -----------------------------------------------------
# Nested Lists
# -----------------------------------------------------
# Lists can contain other lists, allowing you to create nested lists.
# This can be useful for storing matrix-like data structures.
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

# 2D example:
m = [[1, 2], [3, 4]]
print(m[0][1])        # 2

# =====================================================
# Looping through Lists
# =====================================================
# A for loop is the most common way to iterate through items in a list.

# Eg: Sum of all numbers in a list
numbers = [10, 20, 30, 40, 50]
total = 0
for num in numbers:
    total += num
print("Total sum:", total)      # Total sum: 150

# Eg: Doubling each number in a list
numbers = [1, 2, 3, 4, 5]
doubled = []
for num in numbers:
    doubled.append(num * 2)
print("Doubled list:", doubled) # Doubled list: [2, 4, 6, 8, 10]

# Eg: Printing food items
foods = ["Dosa", "Idli", "Sambar", "chutney"]
for food in foods:
    print(f"I like {food}")
# output:
# I like Dosa
# I like Idli
# I like Sambar
# I like chutney

# =====================================================
# List Comprehension
# =====================================================
# Syntax:
# new_list = [expression for item in iterable if condition]

# Eg: Squaring numbers in a list
numbers = [1, 2, 3, 4, 5]
squares = [num ** 2 for num in numbers]
print(squares)          # [1, 4, 9, 16, 25]

# Eg: Filtering even numbers
numbers = [1, 2, 3, 4, 5, 6]
even_numbers = [num for num in numbers if num % 2 == 0]
print(even_numbers)     # [2, 4, 6]

# Eg: Uppercasing kannada words
words = ["Amma", "Appa", "Anna", "Akka"]
uppercased_words = [word.upper() for word in words]
print(uppercased_words) # ['AMMA', 'APPA', 'ANNA', 'AKKA']


# #####################################################
# PART 2: LIST PRACTICE QUESTIONS
# #####################################################

# -----------------------------------------------------
# Q1. Reverse and sort a list: Create a list of numbers and
#     -> Sort it in descending order.
#     -> Reverse the sorted list and print it.
# -----------------------------------------------------
nums = [10, 5, 20, 15, 30]
nums.sort(reverse=True)
print(nums)            # [30, 20, 15, 10, 5]
# print(nums.sort(reverse=True))  # -> None (sort() works in place, returns None)
nums.reverse()
print(nums)            # [5, 10, 15, 20, 30]
# print(nums.reverse())           # -> None (error)

# OR
nums = [10, 20, 30]
print(nums[::-1])      # [30, 20, 10]
print(nums)            # [10, 20, 30]  # reverse the sorted list = original

# -----------------------------------------------------
# Q2. Create a list of 5 items. Add a new item to the end of the list and
#     another at the second position. Remove the third item from the list.
#     Print the list after each operation.
# -----------------------------------------------------
items = ["a", "b", "c", "d", "e", "f"]
items.append("g")
print("after adding at the end:", items)           # ['a','b','c','d','e','f','g']
items.insert(1, "h")
print("after inserting at 2nd position:", items)  # ['a','h','b','c','d','e','f','g']
items.pop(2)
print("after removing 3rd item:", items)          # ['a','h','c','d','e','f','g']

# -----------------------------------------------------
# Q3. WAP to ask the user to enter names of their 3 favourite movies
#     and store them in a list.
# -----------------------------------------------------
movies = []
mov1 = input("enter 1st movie : ")
mov2 = input("enter 2nd movie : ")
mov3 = input("enter 3rd movie : ")

movies.append(mov1)
movies.append(mov2)
movies.append(mov3)
print(movies)
# enter 1st movie: Interstellar
# enter 2nd movie: Shutter island
# enter 3rd movie: Parasite
# ['Interstellar', 'shutter island', 'Parasite']

# (OR)
movies = []
mov = input("enter 1st movie : ")
movies.append(mov)
mov = input("enter 2nd movie : ")
movies.append(mov)
mov = input("enter 3rd movie : ")
movies.append(mov)
print(movies)

# (OR)
movies = []
movies.append(input("enter 1st movie : "))
movies.append(input("enter 2nd movie : "))
movies.append(input("enter 3rd movie : "))
print(movies)

# -----------------------------------------------------
# Q4. WAP to check if a list contain a palindrome of elements.
#     (Hint: Use copy() method)
# -----------------------------------------------------
# Note: Palindrome list eg:
#   [1, 2, 3, 2, 1]
#   [1, "abc", "abc", 1]
# Dry run:
#   list = [1, 2, 3]  -> copy -> [1, 2, 3] -> reverse -> [3, 2, 1]
#   check: are not palindrome
#   but
#   [1, 2, 1] -> copy -> [1, 2, 1] -> reverse -> [1, 2, 1]
#   are palindrome
# We check original and the reverse are same then it's palindrome
list1 = [1, 2, 1]
copy_list1 = list1.copy()
copy_list1.reverse()
if copy_list1 == list1:
    print("palindrome")
else:
    print("NOT palindrome")
# palindrome

# -----------------------------------------------------
# Q5. Write a program to print the squares of even numbers b/w 1 to 10
#     using list comprehension.
# -----------------------------------------------------
squares = [num ** 2 for num in range(1, 11) if num % 2 == 0]
print("Squares of even numbers from 1 to 10:", squares)
# Squares of even numbers from 1 to 10: [4, 16, 36, 64, 100]
# for odd numbers => if num % 2 != 0

# -----------------------------------------------------
# Q6. WAP to print the second character of each name in a list.
# -----------------------------------------------------
l = ["Chandan", "Ranbir", "Suma"]
cl = [x[1] for x in l]      # x[1] -> index
print(cl)                   # ['h', 'a', 'u']

# -----------------------------------------------------
# Q7. WAP to print the number of characters in each name present in a list.
# -----------------------------------------------------
names = ["Anand", "Gitanjali", "krish"]
d = {name: len(name) for name in names}
print(d)                    # {'Anand': 5, 'Gitanjali': 9, 'krish': 5}

# -----------------------------------------------------
# Q8. WAP to print some numbers in a list as input by the user.
# -----------------------------------------------------
# (1)
x = input("Enter list of integers: ")
print(x)
# Enter list of integers: 1 23 54 20
# 1 23 54 20  => but it is in string, but we want as int.

# (2)
x = input("Enter list of integers: ")
print(x.split())
# Enter list of integers: 1 2 32 45
# ['1', '2', '23', '45']
# again the numbers are in str, we want in int.

# (3)
x = input("Enter list of integers: ").split()
print(x)
# Enter list of integers: 1 2 3 4 5
# ['1', '2', '3', '4', '5']  -> again they're in str not in int.

# (4)
x = input("Enter list of integers: ").split()
l = [int(num) for num in x]
print(l)
# Enter list of integers: 1 2 3
# [1, 2, 3]

# OR
l = [int(num) for num in input("Enter list of integers: ").split()]
print(l)
# Enter list of integers: 10 20 30 40
# [10, 20, 30, 40]


# #####################################################
# PART 3: TUPLES (ALL TOPICS)
# #####################################################

# =====================================================
# Tuples
# =====================================================
# A tuple is a built-in datatype that lets us create an immutable
# (unchangeable) sequence of values.
# A tuple is similar to lists, but once a tuple is created, you cannot
# modify it. They are often used to group related data together.

# Syntax:
# my_tuple = (element1, element2, element3, ....)
tup = (2, 1, 3, 4)
print(type(tup))   # <class 'tuple'>

# Note:
tup = (2, 1, 3, 4)
print(tup[0])      # 2

# but, tup[0] = 5  => gives type Error
# 'tuple' object does not support item assignment.
# Reason: Tuples are immutable.

# Note: Creating a tuple with no element or a single element is valid in python.
# Eg:
tup = ()            # -> empty tuple
tup = ("apple",)    # -> single element tuple

# Note: Whenever in tuple, there is a single element we should write it as
# tup = ("ele",)  [the comma is important to mention] or else python will
# assume the single element as int or float, etc (value and not tuple).
# So, ("ele",) should be used.
# Eg:
tup = (1,)
print(type(tup))   # <class 'tuple'>
# but,
tup = (1)
print(type(tup))   # <class 'int'>

# Note: For a multiple element tuple, adding a comma at the end of the
# elements (last element) is optional. Generally we do not add it.
# So, tup = (1, 2, 3, 4) is valid.

# -----------------------------------------------------
# Accessing tuple elements
# -----------------------------------------------------
fruits = ("apple", "banana", "cherry", "date")
print(fruits[0])    # apple
print(fruits[-1])   # date  # negative indexing

# -----------------------------------------------------
# Slicing in tuple
# -----------------------------------------------------
tup = (1, 2, 3, 4)
print(tup[1:3])     # (2, 3)

# -----------------------------------------------------
# Tuple Operations
# -----------------------------------------------------
# 1. Tuple Concatenation: Combine two or more tuples using the + operator.
tuple1 = (1, 2, 3)
tuple2 = (4, 5, 6)
combined_tuple = tuple1 + tuple2
print(combined_tuple)   # (1, 2, 3, 4, 5, 6)

# 2. Tuple Repetition: Repeat a tuple multiple times using the * operator.
repeated_tuple = (1, 2) * 3
print(repeated_tuple)   # (1, 2, 1, 2, 1, 2)

# 3. Tuple Checking Membership: Checking if an item exists in a tuple
#    using the in operator.
Tup = (10, 20, 30, 40, 50)
print(20 in Tup)         # True
print(100 not in Tup)    # True
print(25 in Tup)         # False

# -----------------------------------------------------
# Tuple Methods
# -----------------------------------------------------
# 1. index(): Returns the index of the first occurrence of an element.
tup = (2, 4, 3, 1)
print(tup.index(4))      # 1

# 2. count(): Returns the no. of times an element appears in the tuple.
my_tuple = (1, 2, 3, 1, 1)
print(my_tuple.count(1)) # 3


# #####################################################
# PART 4: TUPLE PRACTICE QUESTIONS
# #####################################################

# -----------------------------------------------------
# Q1. WAP to count the number of students with the "A" grade in the
#     following tuple:
#     ("C", "D", "A", "B", "B", "A")
#     Store the above values in a list and sort them from "A" to "D".
# -----------------------------------------------------
grade_tuple = ("C", "D", "A", "A", "B", "B")
print(grade_tuple.count("A"))   # 2

grade_list = list(grade_tuple)
print(grade_list)               # ['C', 'D', 'A', 'A', 'B', 'B']

grade_list.sort()
print(grade_list)               # ['A', 'A', 'B', 'B', 'C', 'D']