# PART 1: SET

# A set is a collection of unique items that is unordered and unindexed.
# Sets do not allow duplicate values. They are useful for operations
# like union, intersection, and difference.
# Syntax: my_set = {element1, element2, element3, ...}

nums = {1, 2, 3, 4}
# (OR)
collection = {"hello", 1, 2, "World"}

# Repeated elements are stored only once, so this becomes {1, 2}
num_set = {1, 2, 2, 2}

# Empty Set
# Use set(), not {} (which creates an empty dictionary)
collection = {}            # empty dictionary
print(type(collection))    # <class 'dict'>

collection = set()         # empty set
print(type(collection))    # <class 'set'>

# A set can have str, float, int, tuple, but not list.
# Any immutable, hashable value can be added to a set.
# Mutable values like list give TypeError: unhashable type: 'list'

# Set Operations
# Union: all elements from both sets, without duplicates
set1 = {1, 2, 3}
set2 = {2, 3, 4}
print(set1.union(set2))    # {1, 2, 3, 4}
union_set = set1 | set2

# Intersection: elements common to both sets
intersection_set = set1 & set2    # or set1.intersection(set2)

# Difference: elements in the first set but not in the second
difference_set = set1 - set2

# Symmetric Difference: elements in either set, but not in both
sym_diff_set = set1 ^ set2        # or set1.symmetric_difference(set2)

# Q. WAP to perform set operations on two sets
set1 = {1, 2, 3, 4}
set2 = {4, 5, 6, 7}

union_set = set1.union(set2)
print("\nUnion:", union_set)                # {1, 2, 3, 4, 5, 6, 7}

intersection_set = set1.intersection(set2)
print("Intersection:", intersection_set)    # {4}

difference_set = set1.difference(set2)
print("Difference (set1-set2):", difference_set)    # {1, 2, 3}

symmetric_diff_set = set1.symmetric_difference(set2)
print("Symmetric Difference:", symmetric_diff_set)  # {1, 2, 3, 5, 6, 7}

# Set Methods
# add(): adds an element
fruits = {"apple", "cherry", "banana", "lemon"}
fruits.add("banana")

# remove(): removes an element, error if it does not exist
fruits.remove("banana")
print(fruits)              # {'apple', 'cherry', 'lemon'}

# discard(): removes an element, no error if it does not exist
fruits.discard("banana")

# pop(): removes a random element
fruits.pop()

# clear(): removes all elements
fruits.clear()

# Set Practice Questions
# Q. One classroom is required for 1 subject. How many are needed?
subjects = {
    "python", "java", "c++", "python", "python", "javascript",
    "java", "java", "c++", "c"
}
print(subjects)       # {'java', 'python', 'c', 'c++', 'javascript'}
print(len(subjects))  # 5

# Q. Store 9 and 9.0 as separate values in a set
# Method 1
values = {9, 9.0}
print(values)         # {9}
# but
values = {9, "9.0"}
print(values)         # {9, '9.0'}

# Method 2
values = {"9", 9.0}
print(values)         # {9.0, '9'}

# Method 3: using built-in data types
values = {("float", 9.0), ("int", 9)}
print(values)         # {('float', 9.0), ('int', 9)}


# PART 2: DICTIONARY

# A dictionary stores data as key: value pairs. You retrieve or change
# data using the key. Dictionaries are mutable, keep insertion order
# (Python 3.7+) and do NOT allow duplicate keys.
# Real-life dictionary: word (key) <--> meaning (value)

# Creating a Dictionary
# Use curly braces {} or the dict() function
my_dict = {
    "key1": "value1",
    "key2": "value2",
    "key3": "value3"
}

karnataka_food = {
    "Bengaluru": "Bese bele Bath",
    "Mysore": "Mysore Pak",
    "Mangalore": "Neer Dosa"
}

# Accessing Elements
print(karnataka_food["Mysore"])                       # Mysore Pak

# get() doesn't throw an error if the key doesn't exist
print(karnataka_food.get("Mangalore"))                # Neer Dosa
print(karnataka_food.get("Shivamogga", "Not found"))  # Not found

# Adding and Updating
karnataka_food["Shivamogga"] = "kadubu"      # add
print(karnataka_food)
karnataka_food["Bengaluru"] = "Ragi Mudde"   # update

# Removing Elements
print(karnataka_food.pop("Mysore"))   # removes key, returns value
del karnataka_food["Mangalore"]       # removes key
karnataka_food.clear()                # empties the dictionary

# Dictionary Methods
# keys(): all keys        values(): all values
# items(): key-value pairs as tuples
# update(): updates with another dictionary or iterable

student = {
    "Name": "Rohan",
    "Age": 20,
    "Subjects": ["Python", "C", "Java"],  # stores list
    "Topics": ("Dict", "Set")             # stores tuple
}

print("Student Data:", student)
print(type(student))      # <class 'dict'>
# print(student["Surname"])   # KeyError: 'Surname'
print("Keys:", student.keys())
print("Values:", student.values())
print("Items:", student.items())

student.update({"Age": 21})
print("After update:", student)

# A key can be str, int, float, bool or tuple (hashable types).
# Generally it is str. Even {12.99: 94.4} is valid.
# A dict is accessed by key, not by index.

# Nested Dictionaries
student = {
    "name": "rahul kumar",
    "subjects": {"phy": 97, "chem": 98, "math": 95}
}

print(student)
print(student["subjects"])
print(student["subjects"]["chem"])  # 98

# Q. Nested dictionary of family birthdays
birthdays = {
    "Myself": {"Name": "Rohan", "DOB": "04-09-2005"},
    "Father": {"Name": "Rabin", "DOB": "06-06-1978"},
    "Mother": {"Name": "Sumitra", "DOB": "09-11-1980"},
    "Sister": {"Name": "Reet", "DOB": "15-08-2011"}
}

print("Mother's Birthday:", birthdays["Mother"]["DOB"])
birthdays["Grandfather"] = {"Name": "Vishwanath", "DOB": "05-06-1955"}
print("\nAfter adding Grandfather:\n", birthdays)

# Looping through Dictionaries
student_marks = {"Anand": 85, "Gaurav": 90, "Kangana": 78}

for student in student_marks:            # keys
    print(student)

for marks in student_marks.values():     # values
    print(marks)

student_marks = {"Anand": 85, "Geetha": 90, "Kangana": 78}
for student, marks in student_marks.items():   # both
    print(f"{student} scored {marks} marks")

# Dictionary Comprehension
# {key_expr: value_expr for item in iterable if condition}
numbers = [1, 2, 3, 4, 5]
square_dict = {num: num ** 2 for num in numbers}
print(square_dict)    # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

names = ["Anand", "Geetha", "Kumar"]
name_lengths = {name: len(name) for name in names}
print(name_lengths)   # {'Anand': 5, 'Geetha': 6, 'Kumar': 5}

# Cities with population above 10 lakhs
city_population = {
    "Bengaluru": 84,
    "Mysuru": 11,
    "Hubballi": 9,
    "Mangaluru": 5
}
large_cities = {city: population
                for city, population in city_population.items()
                if population > 10}
print(large_cities)   # {'Bengaluru': 84, 'Mysuru': 11}

# Dictionary Practice Questions
# Q. Store word meanings
dictionary = {
    "cat": "a small animal",
    "table": ["a piece of furniture", "list of facts & figures"]
}
print(dictionary)

# Q. Enter marks of 3 subjects and store them one by one
marks = {}
x = int(input("enter phy: "))
marks.update({"phy": x})
x = int(input("enter math: "))
marks.update({"math": x})
x = int(input("enter chem: "))
marks.update({"chem": x})
print(marks)

# Q. Total price of 5 items using a for loop
items = {"Apple": 100, "Banana": 40, "Bread": 60, "Eggs": 80, "Milk": 30}
total_price = 0
for price in items.values():
    total_price += price
print(total_price)    # 310

# Q. List of 3 student dictionaries
students = [
    {"name": "Ravi", "age": 18, "marks": 85},
    {"name": "Anita", "age": 19, "marks": 92},
    {"name": "Kiran", "age": 18, "marks": 78}
]
for student in students:
    print("Name:", student["name"])
    print("Age:", student["age"])
    print("Marks:", student["marks"])
    print()


# PART 3: DIFFERENCES

# Feature     | List            | Tuple       | Dictionary      | Set
# Ordering    | Ordered         | Ordered     | Ordered (3.7+)  | Unordered
# Mutability  | Mutable         | Immutable   | Mutable         | Mutable
# Duplicates  | Allowed         | Allowed     | No dup. keys    | Not allowed
# Indexing    | Yes             | Yes         | No              | No
# Access      | list[0]         | tuple[0]    | dict["key"]     | Not by index
# Add         | append, insert  | Not allowed | dict[key]=value | add
# Update      | list[0]=50      | Not allowed | Change value    | Remove, then add
# Delete      | remove, pop,    | Not allowed | pop(key), del,  | remove, discard,
#             | clear           |             | clear           | pop, clear
# Sorting     | sort, sorted    | sorted      | Sort keys or    | sorted
#             |                 |             | values          |
# Math ops    | +, *            | +, *        | Not applicable  | union, inter-
#             |                 |             |                 | section, diff.
# in test     | Allowed         | Allowed     | Allowed         | Allowed