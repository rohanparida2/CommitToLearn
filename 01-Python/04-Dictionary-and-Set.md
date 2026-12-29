# Sets and Dictionaries

# Part 1: Sets

A **set** is an unordered, unindexed collection of unique items. Duplicate values are stored only once.

## 1. Creating a Set

```python
# Syntax: my_set = {element1, element2, element3}
nums = {1, 2, 3, 4}
mixed = {"hello", 1, 2, "World"}

num_set = {1, 2, 2, 2}
print(num_set)    # {1, 2}
```

### Empty Set

Use `set()` for an empty set, because `{}` creates an empty dictionary.

```python
print(type({}))       # <class 'dict'>
print(type(set()))    # <class 'set'>
```

### Allowed Values

Sets can hold only **hashable** values such as `str`, `int`, `float`, `bool` and `tuple`. Adding a list gives `TypeError: unhashable type: 'list'`.

## 2. Set Operations

| Operation | Symbol | Result |
|---|---|---|
| `union()` | `\|` | All elements from both sets |
| `intersection()` | `&` | Common elements |
| `difference()` | `-` | Elements only in the first set |
| `symmetric_difference()` | `^` | Elements not common to both |

```python
set1 = {1, 2, 3, 4}
set2 = {4, 5, 6, 7}

print(set1.union(set2))                   # {1, 2, 3, 4, 5, 6, 7}
print(set1.intersection(set2))            # {4}
print(set1.difference(set2))              # {1, 2, 3}
print(set1.symmetric_difference(set2))    # {1, 2, 3, 5, 6, 7}
```

## 3. Set Methods

| Method | Use |
|---|---|
| `add()` | Adds an element |
| `remove()` | Removes an element, error if missing |
| `discard()` | Removes an element, no error if missing |
| `pop()` | Removes an arbitrary element |
| `clear()` | Removes all elements |

```python
fruits = {"apple", "cherry", "banana"}
fruits.add("lemon")
fruits.remove("banana")
fruits.discard("banana")    # no error
print(fruits)
fruits.pop()
fruits.clear()
```

## 4. Set Practice Questions

**Q1. Each subject needs one classroom. How many classrooms are needed?**

```python
subjects = {
    "python", "java", "c++", "python", "python",
    "javascript", "java", "java", "c++", "c"
}
print(len(subjects))    # 5
```

**Q2. Store 9 and 9.0 as separate values.**

```python
print({9, 9.0})                       # {9}, treated as the same value
print({9, "9.0"})                     # works
print({"9", 9.0})                     # works
print({("float", 9.0), ("int", 9)})   # works
```

# Part 2: Dictionaries

A **dictionary** stores data in `key: value` pairs.

- It is mutable and keeps insertion order (Python 3.7+).
- It does not allow duplicate keys.
- Keys must be hashable, such as `str`, `int`, `float`, `bool` or `tuple`.

## 1. Creating and Accessing

`get()` does not give an error for a missing key.

```python
food = {
    "Bengaluru": "Bisi Bele Bath",
    "Mysore": "Mysore Pak",
    "Mangalore": "Neer Dosa"
}
print(food["Mysore"])                       # Mysore Pak
print(food.get("Mangalore"))                # Neer Dosa
print(food.get("Shivamogga", "Not found"))  # Not found
```

## 2. Adding and Updating

```python
food["Shivamogga"] = "Kadubu"         # add
food["Bengaluru"] = "Ragi Mudde"      # update
print(food)
```

## 3. Removing Elements

- `pop()` removes a key and returns its value.
- `del` removes a key.
- `clear()` empties the dictionary.

```python
print(food.pop("Mysore"))    # Mysore Pak
del food["Mangalore"]
food.clear()
```

## 4. Dictionary Methods

| Method | Use |
|---|---|
| `keys()` | All keys |
| `values()` | All values |
| `items()` | Key-value pairs as tuples |
| `update()` | Updates the dictionary |

```python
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
```

## 5. Nested Dictionaries

```python
report = {
    "name": "Rahul Kumar",
    "subjects": {"phy": 97, "chem": 98, "math": 95}
}
print(report["subjects"])
print(report["subjects"]["chem"])    # 98
```

## 6. Looping

```python
student_marks = {"Anand": 85, "Geetha": 90, "Kangana": 78}

for name in student_marks:                  # keys
    print(name)

for mark in student_marks.values():         # values
    print(mark)

for name, mark in student_marks.items():    # both
    print(f"{name} scored {mark} marks")
```

## 7. Dictionary Comprehension

**Syntax:** `{key: value for item in iterable if condition}`

```python
squares = {n: n ** 2 for n in [1, 2, 3, 4, 5]}
print(squares)

names = ["Anand", "Geetha", "Kumar"]
lengths = {name: len(name) for name in names}
print(lengths)

population = {"Bengaluru": 84, "Mysuru": 11, "Hubballi": 9, "Mangaluru": 5}
large = {city: p for city, p in population.items() if p > 10}
print(large)    # {'Bengaluru': 84, 'Mysuru': 11}
```

## 8. Dictionary Practice Questions

**Q1. Store word meanings.**

```python
words = {
    "cat": "a small animal",
    "table": ["a piece of furniture", "list of facts & figures"]
}
print(words)
```

**Q2. Store family birthdays, then add a member.**

```python
birthdays = {
    "Myself": {"Name": "Rohan", "DOB": "04-09-2005"},
    "Father": {"Name": "Rabin", "DOB": "06-06-1978"},
    "Mother": {"Name": "Sumitra", "DOB": "09-11-1980"},
    "Sister": {"Name": "Reet", "DOB": "15-08-2011"}
}
print(birthdays["Mother"]["DOB"])

birthdays["Grandfather"] = {"Name": "Vishwanath", "DOB": "05-06-1955"}
print(birthdays)
```

**Q3. Enter the marks of 3 subjects.**

```python
marks = {}
for subject in ["phy", "math", "chem"]:
    marks[subject] = int(input(f"Enter {subject}: "))
print(marks)
```

**Q4. Find the total price of 5 items.**

```python
items = {"Apple": 100, "Banana": 40, "Bread": 60, "Eggs": 80, "Milk": 30}
total = 0
for price in items.values():
    total += price
print(total)    # 310
```

**Q5. Print the details of 3 students.**

```python
students = [
    {"name": "Ravi", "age": 18, "marks": 85},
    {"name": "Anita", "age": 19, "marks": 92},
    {"name": "Kiran", "age": 18, "marks": 78}
]
for s in students:
    print(s["name"], s["age"], s["marks"])
```

# Part 3: List vs Tuple vs Dictionary vs Set

| Feature | List | Tuple | Dictionary | Set |
|---|---|---|---|---|
| Ordering | Ordered | Ordered | Ordered (3.7+) | Unordered |
| Mutability | Mutable | Immutable | Mutable | Mutable |
| Duplicates | Allowed | Allowed | No duplicate keys | Not allowed |
| Indexing | Yes | Yes | No (uses keys) | No |
| Access | `list[0]` | `tuple[0]` | `dict["key"]` | Loop / `in` |
| Add | `append`, `insert` | Not allowed | `dict[key] = value` | `add` |
| Update | `list[0] = 50` | Not allowed | `dict[key] = value` | Remove + add |
| Delete | `remove`, `pop`, `clear` | Not allowed | `pop`, `del`, `clear` | `remove`, `discard`, `pop`, `clear` |
| Sorting | `sort()`, `sorted()` | `sorted()` | `sorted()` | `sorted()` |
| Operations | `+`, `*` | `+`, `*` | `\|`, `\|=` (3.9+) | `\|`, `&`, `-`, `^` |
| `in` test | Allowed | Allowed | Allowed (keys) | Allowed |