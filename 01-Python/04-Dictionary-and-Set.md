# PART 1: SETS


# 1.1 Introduction
# A set is an unordered, unindexed collection of unique items.
# It is useful for union, intersection and difference.
# Syntax: my_set = {element1, element2, element3}

nums = {1, 2, 3, 4}
mixed = {"hello", 1, 2, "World"}

num_set = {1, 2, 2, 2}
print(num_set)    # {1, 2}  (repeated elements are stored once)


# 1.2 Empty Set
# Use set(), because {} creates an empty dictionary.

empty_dict = {}
print(type(empty_dict))    # <class 'dict'>

empty_set = set()
print(type(empty_set))     # <class 'set'>


# 1.3 Allowed Values
# A set can hold hashable values such as str, int, float and tuple.
# A list is mutable, so adding it gives:
# TypeError: unhashable type: 'list'


# 1.4 Set Operations
set1 = {1, 2, 3, 4}
set2 = {4, 5, 6, 7}

# Union: all elements from both sets
print(set1.union(set2))    # {1, 2, 3, 4, 5, 6, 7}

# Intersection: common elements
print(set1.intersection(set2))    # {4}

# Difference: in set1 but not in set2
print(set1.difference(set2))    # {1, 2, 3}

# Symmetric difference: in either set, but not both
print(set1.symmetric_difference(set2))    # {1, 2, 3, 5, 6, 7}

# Short forms: set1 | set2, set1 & set2, set1 - set2, set1 ^ set2


# 1.5 Set Methods
fruits = {"apple", "cherry", "banana"}

fruits.add("lemon")        # adds an element
fruits.remove("banana")    # removes it, error if missing
print(fruits)              # {'apple', 'cherry', 'lemon'}

fruits.discard("banana")   # no error if missing
fruits.pop()               # removes a random element
fruits.clear()             # removes all elements


# 1.6 Practice Questions

# Q1. One classroom is needed per subject. How many classrooms?
subjects = {
    "python", "java", "c++", "python", "python",
    "javascript", "java", "java", "c++", "c"
}
print(len(subjects))    # 5

# Q2. Store 9 and 9.0 as separate values in a set.
print({9, 9.0})      # {9}  (treated as the same value)
print({9, "9.0"})    # {9, '9.0'}
print({"9", 9.0})    # {'9', 9.0}

values = {("float", 9.0), ("int", 9)}
print(values)        # {('float', 9.0), ('int', 9)}



# PART 2: DICTIONARIES


# 2.1 Introduction
# A dictionary stores data in key: value pairs.
# It is mutable, keeps insertion order (Python 3.7+)
# and does not allow duplicate keys.
# Real-life dictionary: word (key) and meaning (value)


# 2.2 Creating a Dictionary
# Use curly braces {} or the dict() function.

food = {
    "Bengaluru": "Bisi Bele Bath",
    "Mysore": "Mysore Pak",
    "Mangalore": "Neer Dosa"
}


# 2.3 Accessing Elements
print(food["Mysore"])           # Mysore Pak
print(food.get("Mangalore"))    # Neer Dosa

# get() does not give an error for a missing key
print(food.get("Shivamogga", "Not found"))    # Not found


# 2.4 Adding and Updating
food["Shivamogga"] = "Kadubu"        # add
food["Bengaluru"] = "Ragi Mudde"     # update
print(food)


# 2.5 Removing Elements
print(food.pop("Mysore"))    # Mysore Pak
del food["Mangalore"]        # removes the key
food.clear()                 # empties the dictionary


# 2.6 Dictionary Methods
student = {
    "Name": "Rohan",
    "Age": 20,
    "Subjects": ["Python", "C", "Java"],
    "Topics": ("Dict", "Set")
}

print(student.keys())      # all keys
print(student.values())    # all values
print(student.items())     # key-value pairs as tuples

student.update({"Age": 21})
print(student["Age"])      # 21

# print(student["Surname"])    # KeyError: 'Surname'


# 2.7 Types of Keys
# Keys must be hashable: str, int, float, bool or tuple.
# Strings are the most common. {12.99: 94.4} is also valid.


# 2.8 Nested Dictionaries
report = {
    "name": "Rahul Kumar",
    "subjects": {"phy": 97, "chem": 98, "math": 95}
}

print(report["subjects"])            # {'phy': 97, 'chem': 98, 'math': 95}
print(report["subjects"]["chem"])    # 98


# 2.9 Looping through a Dictionary
student_marks = {"Anand": 85, "Geetha": 90, "Kangana": 78}

for name in student_marks:              # keys
    print(name)

for mark in student_marks.values():     # values
    print(mark)

for name, mark in student_marks.items():    # both
    print(f"{name} scored {mark} marks")


# 2.10 Dictionary Comprehension
# Syntax: {key: value for item in iterable if condition}

squares = {n: n ** 2 for n in [1, 2, 3, 4, 5]}
print(squares)    # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

names = ["Anand", "Geetha", "Kumar"]
lengths = {name: len(name) for name in names}
print(lengths)    # {'Anand': 5, 'Geetha': 6, 'Kumar': 5}

# Cities with population above 10 lakhs
population = {"Bengaluru": 84, "Mysuru": 11, "Hubballi": 9, "Mangaluru": 5}
large = {city: p for city, p in population.items() if p > 10}
print(large)      # {'Bengaluru': 84, 'Mysuru': 11}


# 2.11 Practice Questions

# Q1. Store word meanings.
words = {
    "cat": "a small animal",
    "table": ["a piece of furniture", "list of facts & figures"]
}
print(words)

# Q2. Create a dictionary of family birthdays.
birthdays = {
    "Myself": {"Name": "Rohan", "DOB": "04-09-2005"},
    "Father": {"Name": "Rabin", "DOB": "06-06-1978"},
    "Mother": {"Name": "Sumitra", "DOB": "09-11-1980"},
    "Sister": {"Name": "Reet", "DOB": "15-08-2011"}
}
print(birthdays["Mother"]["DOB"])    # 09-11-1980

birthdays["Grandfather"] = {"Name": "Vishwanath", "DOB": "05-06-1955"}
print(birthdays)

# Q3. Enter marks of 3 subjects and store them.
marks = {}
marks["phy"] = int(input("Enter phy: "))
marks["math"] = int(input("Enter math: "))
marks["chem"] = int(input("Enter chem: "))
print(marks)

# Q4. Find the total price of 5 items.
items = {"Apple": 100, "Banana": 40, "Bread": 60, "Eggs": 80, "Milk": 30}
total = 0
for price in items.values():
    total += price
print(total)    # 310

# Q5. Print the details of 3 students.
students = [
    {"name": "Ravi", "age": 18, "marks": 85},
    {"name": "Anita", "age": 19, "marks": 92},
    {"name": "Kiran", "age": 18, "marks": 78}
]
for s in students:
    print("Name:", s["name"])
    print("Age:", s["age"])
    print("Marks:", s["marks"])
    print()



# PART 3: DIFFERENCE TABLE

# Feature    | List           | Tuple       | Dictionary      | Set
# Ordering   | Ordered        | Ordered     | Ordered (3.7+)  | Unordered
# Mutability | Mutable        | Immutable   | Mutable         | Mutable
# Duplicates | Allowed        | Allowed     | No dup. keys    | Not allowed
# Indexing   | Yes            | Yes         | No              | No
# Access     | list[0]        | tuple[0]    | dict["key"]     | Loop / in
# Add        | append, insert | Not allowed | dict[key]=value | add
# Update     | list[0]=50     | Not allowed | dict[key]=value | Remove + add
# Delete     | remove, pop,   | Not allowed | pop, del,       | remove, discard,
#            | clear          |             | clear           | pop, clear
# Sorting    | sort, sorted   | sorted      | sorted          | sorted
# Operations | +, *           | +, *        | |, |= (3.9+)    | |, &, -, ^
# in test    | Allowed        | Allowed     | Allowed (keys)  | Allowed