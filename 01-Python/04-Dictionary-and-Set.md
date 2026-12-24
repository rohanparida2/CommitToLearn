# PART 1: SETS

# Introduction
print("A set is an unordered, unindexed collection of unique items.")
print("Duplicate values are stored only once.")
print("Syntax: my_set = {element1, element2, element3}")
nums = {1, 2, 3, 4}
mixed = {"hello", 1, 2, "World"}
num_set = {1, 2, 2, 2}
print(num_set)

# Empty Set
print("Use set() for an empty set. {} creates an empty dictionary.")
print(type({}))
print(type(set()))

# Allowed Values
print("Sets can hold hashable values: str, int, float, tuple.")
print("Adding a list gives TypeError: unhashable type: 'list'")

# Set Operations
print("union (|): all elements from both sets")
print("intersection (&): common elements")
print("difference (-): elements only in the first set")
print("symmetric_difference (^): elements not common to both")
set1 = {1, 2, 3, 4}
set2 = {4, 5, 6, 7}
print(set1.union(set2))
print(set1.intersection(set2))
print(set1.difference(set2))
print(set1.symmetric_difference(set2))

# Set Methods
print("add(): adds an element")
print("remove(): removes an element, error if missing")
print("discard(): removes an element, no error if missing")
print("pop(): removes a random element")
print("clear(): removes all elements")
fruits = {"apple", "cherry", "banana"}
fruits.add("lemon")
fruits.remove("banana")
fruits.discard("banana")
print(fruits)
fruits.pop()
fruits.clear()

# Set Practice Questions
print("Q1. One classroom per subject. How many are needed?")
subjects = {
    "python", "java", "c++", "python", "python",
    "javascript", "java", "java", "c++", "c"
}
print(len(subjects))

print("Q2. Store 9 and 9.0 as separate values.")
print({9, 9.0})
print({9, "9.0"})
print({"9", 9.0})
print({("float", 9.0), ("int", 9)})


# PART 2: DICTIONARIES

# Introduction
print("A dictionary stores data in key: value pairs.")
print("It is mutable and keeps insertion order (Python 3.7+).")
print("It does not allow duplicate keys.")
print("Keys can be str, int, float, bool or tuple.")

# Creating and Accessing
print("get() does not give an error for a missing key.")
food = {
    "Bengaluru": "Bisi Bele Bath",
    "Mysore": "Mysore Pak",
    "Mangalore": "Neer Dosa"
}
print(food["Mysore"])
print(food.get("Mangalore"))
print(food.get("Shivamogga", "Not found"))

# Adding and Updating
food["Shivamogga"] = "Kadubu"
food["Bengaluru"] = "Ragi Mudde"
print(food)

# Removing Elements
print("pop(): removes a key and returns its value")
print("del: removes a key")
print("clear(): empties the dictionary")
print(food.pop("Mysore"))
del food["Mangalore"]
food.clear()

# Dictionary Methods
print("keys(): all keys")
print("values(): all values")
print("items(): key-value pairs as tuples")
print("update(): updates the dictionary")
student = {
    "Name": "Rohan",
    "Age": 20,
    "Subjects": ["Python", "C", "Java"],
    "Topics": ("Dict", "Set")
}
print(student.keys())
print(student.values())
print(student.items())
student.update({"Age": 21})
print(student)

# Nested Dictionaries
report = {
    "name": "Rahul Kumar",
    "subjects": {"phy": 97, "chem": 98, "math": 95}
}
print(report["subjects"])
print(report["subjects"]["chem"])

# Looping
student_marks = {"Anand": 85, "Geetha": 90, "Kangana": 78}
for name in student_marks:
    print(name)
for mark in student_marks.values():
    print(mark)
for name, mark in student_marks.items():
    print(f"{name} scored {mark} marks")

# Dictionary Comprehension
print("Syntax: {key: value for item in iterable if condition}")
squares = {n: n ** 2 for n in [1, 2, 3, 4, 5]}
print(squares)

names = ["Anand", "Geetha", "Kumar"]
lengths = {name: len(name) for name in names}
print(lengths)

population = {"Bengaluru": 84, "Mysuru": 11, "Hubballi": 9, "Mangaluru": 5}
large = {city: p for city, p in population.items() if p > 10}
print(large)

# Dictionary Practice Questions
print("Q1. Store word meanings.")
words = {
    "cat": "a small animal",
    "table": ["a piece of furniture", "list of facts & figures"]
}
print(words)

print("Q2. Store family birthdays, then add a member.")
birthdays = {
    "Myself": {"Name": "Rohan", "DOB": "04-09-2005"},
    "Father": {"Name": "Rabin", "DOB": "06-06-1978"},
    "Mother": {"Name": "Sumitra", "DOB": "09-11-1980"},
    "Sister": {"Name": "Reet", "DOB": "15-08-2011"}
}
print(birthdays["Mother"]["DOB"])
birthdays["Grandfather"] = {"Name": "Vishwanath", "DOB": "05-06-1955"}
print(birthdays)

print("Q3. Enter marks of 3 subjects.")
marks = {}
for subject in ["phy", "math", "chem"]:
    marks[subject] = int(input(f"Enter {subject}: "))
print(marks)

print("Q4. Total price of 5 items.")
items = {"Apple": 100, "Banana": 40, "Bread": 60, "Eggs": 80, "Milk": 30}
total = 0
for price in items.values():
    total += price
print(total)

print("Q5. Print the details of 3 students.")
students = [
    {"name": "Ravi", "age": 18, "marks": 85},
    {"name": "Anita", "age": 19, "marks": 92},
    {"name": "Kiran", "age": 18, "marks": 78}
]
for s in students:
    print(s["name"], s["age"], s["marks"])


# PART 3: DIFFERENCE TABLE
print("Feature    | List           | Tuple       | Dictionary      | Set")
print("Ordering   | Ordered        | Ordered     | Ordered (3.7+)  | Unordered")
print("Mutability | Mutable        | Immutable   | Mutable         | Mutable")
print("Duplicates | Allowed        | Allowed     | No dup. keys    | Not allowed")
print("Indexing   | Yes            | Yes         | No              | No")
print('Access     | list[0]        | tuple[0]    | dict["key"]     | Loop / in')
print("Add        | append, insert | Not allowed | dict[key]=value | add")
print("Update     | list[0]=50     | Not allowed | dict[key]=value | Remove + add")
print("Delete     | remove, pop,   | Not allowed | pop, del,       | remove, discard,")
print("           | clear          |             | clear           | pop, clear")
print("Sorting    | sort, sorted   | sorted      | sorted          | sorted")
print("Operations | +, *           | +, *        | |, |= (3.9+)    | |, &, -, ^")
print("in test    | Allowed        | Allowed     | Allowed (keys)  | Allowed")