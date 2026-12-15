# Chapter 2: Conditional Statements and String

## Conditional Statements

A condition decides which block of code runs.
Eg: age 18+ -> vote, driving licence; or grade = A if marks >= 80

### if-elif-else (syntax)

```python
if (condition):
    statement1      # 4 spaces gap due to indentation (proper spacing)
elif (condition):
    statement2
else:
    statementN
```

```python
if (age >= 18):
    print("Vote")
elif (age < 18):
    print("Underage")
```

> **Note:** A conditional statement can be written in 3 ways:
> 1. `if-elif-else`
> 2. `if-elif`
> 3. `if`

### Eg: Traffic colours code

- Red -> "stop"
- Green -> "go"
- Yellow -> "look out"
- Blue/white -> "light is broken"

```python
light = input("Light: ")
if (light == "red"):
    print("stop")
elif (light == "yellow"):
    print("look out")
elif (light == "green"):
    print("go")
else:
    print("light is broken")
```

### Eg: Grades of student code

| Marks   | Grade |
|---------|-------|
| 90-100  | A     |
| 80-89   | B     |
| 70-79   | C     |
| others  | D     |

```python
marks = int(input("marks : "))
if (marks >= 90):
    print("A")
elif (marks >= 80 and marks < 90):
    print("B")
elif (marks >= 70 and marks < 80):
    print("C")
else:
    print("D")
```

### Eg: Print output for (S -> Salary, M -> Male, F -> Female)

```python
S = int(input("S: "))
G = input("M/F: ")
if (S == 1 or S == 2 and G == "M"):
    print("bonus is 100")
elif (S == 3 or S == 4 or G == "F"):
    print("bonus is 200")
elif (S == 5 and G == "M"):
    print("bonus is 300")
else:
    print("no bonus")
```

**i) S = 5 & G = M**

```
if   : (F or (F and T))      -> (F or F) -> False
elif : (F or F) or F         -> False
elif : T and T               -> True
Output: bonus is 300
```

**ii) S = 2 & G = F**

```
if   : F or (T and F)        -> (F or F) -> False
elif : (F or F) or T         -> True
Output: bonus is 200
```

---

## Single line if / Ternary operator

Written in a single line.

**Method 1:** `<var> = <val1> if <condition> else <val2>`

```python
food = input("food: ")
eat = "yes" if food == "cake" else "no"
print(eat)
```

**Method 2:** `<stt1> if <condition> else <stt2>` (stt -> statement)

```python
food = input("food: ")
print("sweet") if food == "cake" or food == "jalebi" else print("not sweet")
```

**Method 3: Clever if / Ternary operator:** `<var> = (false_val, true_val)[condition]`

```python
age = int(input("age : "))
vote = ("yes", "no")[age < 18]

sal = float(input("Salary : "))
tax = sal * (0.1, 0.2)[sal > 50000]
print(tax)
```

---

## Type Conversion / Type Casting

Implicit conversion: int + float gives float (float > int).

```python
a = 2
b = 4.25
sum = a + b
print(sum)       # 6.25  (2.0 + 4.25 = 6.25)
```

But if `a` is a string (e.g. taken from `input()`):

```python
a = "2"
b = 4.25
print(type(a))   # <class 'str'>
print(a + b)     # TypeError: can only concatenate str (not "float") to str
```

**Using type conversion, correct method:**

```python
a = int("2")
b = 4.25
print(type(a))   # <class 'int'>
print(a + b)     # 6.25
```

**Why this problem?**
The result of `input()` is always a `str`. So:

- `int(input())` -> results in int
- `float(input())` -> results in float

### Type casting with examples

**1) String -> Integer**

```python
num_str = "10"
num_int = int(num_str)
print(num_int + 5)    # 15
```

**2) Float -> Integer**

```python
num_float = 12.9
num_int = int(num_float)
print(num_int)        # 12  [decimal part is removed]
```

**3) Integer -> Float**

```python
num_int = 7
num_float = float(num_int)
print(num_float)      # 7.0
```

**4) Integer -> String**

```python
num = 100
num_str = str(num)
print("Value is " + num_str)   # Value is 100
```

**5) String (decimal) -> Float**

```python
num_str = "45.67"
num_float = float(num_str)
print(num_float + 4.33)        # 50.0
```

---

## Practice Questions (Conditionals and Type Casting)

### 1) Calculate Simple Interest

```python
P = float(input("Enter Principal amount : "))
R = float(input("Enter Rate of interest : "))
T = float(input("Enter Time (in years) : "))
SI = (P * R * T) / 100
print("Simple Interest =", SI)
# Enter Principal amount : 1000
# Enter Rate of interest : 5
# Enter Time (in years) : 2
# Simple Interest = 100.0
```

### 2) Input 2 numbers and print their sum

```python
first = int(input("enter first : "))
second = int(input("enter second : "))
print("sum =", first + second)
# enter first : 20
# enter second : 50
# sum = 70
```

### 3) Input side of a square and print its area

```python
side = float(input("enter square side : "))
print("area =", side * side)
# enter square side : 4
# area = 16.0
```

### 4) Input floating point numbers and print their average

```python
a = float(input("enter first no : "))
b = float(input("enter second no : "))
print("avg =", (a + b) / 2)      # for 3 numbers use (a + b + c) / 3
# enter first no : 16.5
# enter second no : 3.5
# avg = 10.0
```

### 5) Input 2 int numbers a & b. Print True if a >= b, else False

```python
a = int(input("enter first : "))
b = int(input("enter second : "))
print(a >= b)
# enter first : 15
# enter second : 2
# True
```

### 6) Largest of 3 numbers using conditional statements

```python
a = int(input("Enter first number : "))
b = int(input("Enter second number : "))
c = int(input("Enter third number : "))

if a >= b and a >= c:
    largest = a
elif b >= a and b >= c:
    largest = b
else:
    largest = c

print("The largest number is :", largest)
# Enter first number : 15
# Enter second number : 20
# Enter third number : 10
# The largest number is : 20
```

> **Note:** Python also has an easy shortcut: `largest = max(a, b, c)`

### 7) Print if a number N is EVEN or ODD

```python
N = int(input("Enter a number : "))
if N % 2 == 0:
    print("EVEN")
else:
    print("ODD")
# Enter a number : 7
# ODD
```

### 8) Print all multiples of 3 between 10 and 50

**Method 1: Using for loop**

```python
for i in range(10, 51):
    if i % 3 == 0:
        print(i)
```

**Method 2: Using while loop**

```python
i = 10
while i <= 50:
    if i % 3 == 0:
        print(i)
    i += 1
```

Output: `12 15 18 21 24 27 30 33 36 39 42 45 48`

### 9) Check if a number is a multiple of 7 or not

```python
x = int(input("enter a number : "))
if (x % 7 == 0):
    print("multiple of 7")
else:
    print("not a multiple")
# enter a number : 21
# multiple of 7
```

`x % 7 == 0` -> x = 7, 14, 21, 28, ...

---

## Continuation of Conditional Statements

### Nested if statements

An `if` statement within another `if` statement is a nested if. This is called nesting.

```python
day = "Saturday"
is_raining = False

if day == "Saturday" or day == "Sunday":
    if not is_raining:
        print("Let's visit Mysuru!")
    else:
        print("It's raining, let's stay home.")
else:
    print("It's a weekday, let's wait for the weekend.")
```

### Match-case statement (Python 3.10+)

Syntax:

```python
match variable:
    case value1:
        # code block for value1
    case value2:
        # code block for value2
    case _:
        # default case
```

```python
day = "Sunday"
match day:
    case "Monday":
        print("Weekday")
    case "Friday":
        print("Almost weekday")
    case "Saturday" | "Sunday":
        print("Weekend")
    case _:
        print("Just another weekday")
# Weekend
```

### Practice Questions

**Q. Bus pass:** If age is below 5 years, the bus pass is free. If they are 60 years or older, they get a senior citizen discount. Otherwise, they pay the full price.

```python
age = int(input("Enter your age: "))
if age < 5:
    print("You are eligible for a free bus pass.")
elif age >= 60:
    print("You are eligible for a senior citizen discount.")
else:
    print("You have to pay the full price for the bus pass.")
# Enter your age: 20
# You have to pay the full price for the bus pass.
```

**Q. Library membership [using nested if]:** Under 18 -> student membership, fee ₹200. 60 or older -> senior citizen membership, fee ₹150. Otherwise -> regular membership.

```python
age = int(input("Enter your age: "))
if age < 18 or age >= 60:
    if age < 18:
        print("You are eligible for a student membership.")
        print("Membership fee: ₹200")
    else:
        print("You are eligible for a senior citizen membership.")
        print("Membership fee: ₹150")
else:
    print("You are eligible for a regular membership.")
    print("Membership fee: ₹300")
# Enter your age: 65
# You are eligible for a senior citizen membership.
# Membership fee: ₹150
```

**Q. Meal time checker:** Create a program that checks the time of day (24-hour format) and prints whether it's time for breakfast, lunch, or dinner.

- Breakfast: 8 AM
- Lunch: 1 PM
- Dinner: 8 PM
- If none of these times, print "It's not meal time."

```python
time = int(input("Enter the time in 24-hour format (0-23): "))
if time == 8:
    print("It's Breakfast time!")
elif time == 13:
    print("It's Lunch time!")
elif time == 20:
    print("It's Dinner time!")
else:
    print("It's not meal time.")
# Enter the time in 24-hour format (0-23): 20
# It's Dinner time!
```

---

## Loops

Loops are a programming structure that repeats a set of instructions as long as a specified condition is True.

There are two types of loops in Python:

1. `while` loop
2. `for` loop

---

## While Loops

The while loop repeatedly executes a block of code as long as the condition is true.

Syntax:

```python
while condition:
    # some work
```

```python
i = 1               # i = iterator
while i <= 5:
    print("hello")
    i += 1
# hello (5 times)

print(i)            # 6
```

| i | Output  |
|---|---------|
| 1 | "hello" |
| 2 | "hello" |
| 3 | "hello" |
| 4 | "hello" |
| 5 | "hello" |
| 6 | (stops) |

```python
i = 1
while i <= 5:
    print(i)
    i += 1          # incrementing
# 1 2 3 4 5
```

### Practice Questions

**Q. Print numbers from 100 to 1**

```python
i = 100
while i >= 1:       # stopping condition
    print(i)
    i -= 1          # decrementing
# 100 99 ... 1
```

**Q. Print the multiplication table of a number n**

```python
n = int(input("enter a number : "))
i = 1
while i <= 10:
    print(n * i)
    i += 1
# n = 3 -> 3 6 9 ... 30
```

**Q. [TRAVERSING] Print the elements of the following list using a loop:** `[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]`

```python
nums = [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
idx = 0
while idx < len(nums):
    print(nums[idx])
    idx += 1
# 1 4 9 ... 100
```

Loops are used for sequential traversal. For traversing list, str, tuples, etc.

**Q. [SEARCHING] Search for a number x in this tuple using loop:** `(1, 4, 9, 16, 25, 36, 49, 64, 81, 100)`

```python
nums = (1, 4, 9, 16, 25, 36, 49, 64, 81, 100)
x = 36
i = 0
while i < len(nums):
    if (nums[i] == x):
        print("FOUND at idx", i)
    i += 1
# FOUND at idx 5
```

---

## Break and Continue keywords

**Break:** used to terminate the loop when encountered.

```python
i = 1
while i <= 5:
    print(i)
    if (i == 3):
        break
    i += 1
print("end of loop")
# 1
# 2
# 3
# end of loop
```

**[SEARCHING] with break:**

```python
nums = (1, 4, 9, 16, 25, 36, 64, 36)
x = 36
i = 0
while i < len(nums):
    if (nums[i] == x):
        print("FOUND at idx", i)
        break
    else:
        print("finding...")
    i += 1
print("end of loop")
# finding... (5 times)
# FOUND at idx 5
# end of loop
```

**Continue:** used to skip the current iteration and move on to the next one.

```python
i = 0
while i <= 5:
    if (i == 3):
        i += 1
        continue
    print(i)
    i += 1
# 0 1 2 4 5
```

**Eg: To print odd numbers (1 to 10)**

```python
i = 1
while i <= 10:
    if (i % 2 == 0):      # even -> skip
        i += 1
        continue
    print(i)
    i += 1
# 1 3 5 7 9
```

For even numbers, skip the odd ones instead: `if (i % 2 != 0)`

---

## Practice Questions (while loops)

**Q. Ask the user for a PIN until they enter the correct one (while loop for user input)**

```python
pin = ""
correct_pin = "1234"
while pin != correct_pin:
    pin = input("Enter your PIN: ")
    if pin != correct_pin:
        print("Incorrect PIN. Try again.")
print("PIN accepted. You can proceed.")
```

**Q. KSRTC bus seat availability:** simulate a KSRTC bus seat booking system. The bus has 5 available seats. Each time a seat is booked, the available seats decrease.

```python
available_seats = 5
while available_seats > 0:
    print(f"{available_seats} seats available.")
    booking = input("Do you want to book a seat? (yes/no): ")
    if booking == "yes":
        available_seats -= 1
        print("Seat booked!")
    else:
        print("No booking made.")
print("All seats are booked!")
# 5 seats available.
# Do you want to book a seat? (yes/no): yes
# Seat booked!
# 4 seats available.
# ...
# 1 seats available.
# Do you want to book a seat? (yes/no): yes
# Seat booked!
# All seats are booked!
```

**Q. Snack machine:** allow users to buy snacks as long as both the machine has snacks and the user has money.

```python
snacks_available = 3
money = 10

while snacks_available > 0 and money > 0:
    print(f"Snacks available: {snacks_available}. Money: ₹{money}")
    buy = input("Do you want to buy a snack for ₹5? (yes/no): ").lower()
    if buy == "yes" and money >= 5:
        snacks_available -= 1
        money -= 5
        print("Snack purchased!")
    else:
        print("No purchase made.")

print("Either snacks are sold out or you are out of money.")
```

**Q. Countdown timer:** count down from 10 to 1 using a while loop and print "Happy New Year!" after the countdown is over.

```python
count = 10
while count > 0:
    print(count)
    count -= 1
print("Happy New Year!")
# 10 9 8 7 6 5 4 3 2 1
# Happy New Year!
```

### Nested while loops

A while loop within another while loop.

**Eg: Multiplication table (1 to 3)**

```python
i = 1
while i <= 3:               # outer loop for number 1 to 3
    j = 1
    while j <= 5:           # inner loop for number up to 5 for multiplication
        print(f"{i} x {j} = {i * j}")
        j += 1
    print("----")           # separator line
    i += 1
# 1 x 1 = 1
# 1 x 2 = 2
# ...
# 1 x 5 = 5
# ----
# 2 x 1 = 2
# ...
# 3 x 5 = 15
```

**Q. Print the square pattern using nested while loop**

```python
i = 1
while i <= 4:
    j = 1
    while j <= 4:
        print("*", end=" ")
        j += 1
    print()
    i += 1
# * * * *
# * * * *
# * * * *
# * * * *
```

---

## For Loop

A for loop is used to iterate over a sequence and execute a block of code repeatedly for each element in the sequence.

Syntax (`el` = variable; sequence can be list, tuple, string, range):

```python
for el in sequence:
    # some work
```

```python
cities = ["Bengaluru", "Mysuru", "Hubballi", "Mangaluru"]
for city in cities:
    print(city)
# Bengaluru
# Mysuru
# Hubballi
# Mangaluru
```

Here, `cities` is a list, and the for loop iterates over each item (`city`) in that list.

**Looping over a tuple**

```python
tup = (1, 2, 3, 4)
for num in tup:
    print(num)
# 1 2 3 4
```

**Looping over strings**

```python
str = "Christmas"      # (better to avoid naming a variable "str")
for char in str:
    if (char == 'i'):
        print("i found")
        break
    else:
        print(char)
# c
# h
# r
# i found
```

**Eg: [LINEAR SEARCHING]** Search for a number x in this list using for loop: `[1, 4, 9, 16, 25, 36, 49, 64, 81, 100, 49]`

```python
nums = [1, 4, 9, 16, 25, 36, 49, 64, 81, 100, 49]
x = 49
idx = 0
for el in nums:
    if (el == x):
        print("Number found at idx", idx)
    idx += 1
# Number found at idx 6
# Number found at idx 10
```

### range() function

The range function returns a sequence of numbers, starting from 0 by default, incrementing by 1 (by default), and stopping before a specified number.

Syntax: `range(start, stop, step)`

- **start:** the starting value (inclusive), optional
- **stop:** the ending value (exclusive), compulsory
- **step:** the increment (optional, default is 1)

```python
for el in range(5):          # stop
    print(el)

for el in range(1, 5):       # start, stop
    print(el)

for el in range(1, 5, 2):    # start, stop, step
    print(el)
```

**Eg: Counting from 1 to 10**

```python
for i in range(1, 11):
    print(i)
# 1 2 3 4 5 6 7 8 9 10
```

**Eg: Counting from 1 to 10 by 2**

```python
for i in range(1, 11, 2):
    print(i)
# 1 3 5 7 9
```

**Eg: Counting from 100 to 1**

```python
for i in range(100, 0, -1):
    print(i)
# 100 99 98 ... 1
```

**Eg: Print the multiplication table of a number n**

```python
n = int(input("enter number: "))
for i in range(1, 11):
    print(n * i)
# enter number: 12
# 12 24 36 ... 120
```

### Nested for loops

**Eg: Multiplication table**

```python
for i in range(1, 6):
    for j in range(1, 6):
        print(f"{i} x {j} = {i * j}")
    print()          # to print an empty line after each table
# 1 x 1 = 1
# 1 x 2 = 2
# ...
# 5 x 5 = 25
```

---

## pass statement

`pass` is a null statement that does nothing. It is used as a placeholder for future code.

```python
for el in range(10):
    pass
```

```python
for i in range(5):
    # empty
print("some useful work")     # gives error as loop was empty
```

But:

```python
for i in range(5):
    pass
print("Some useful work")
# Some useful work
```

## break statement

Used to exit a loop early when a certain condition is met.

Eg: Stop the loop when you find a specific item

```python
cities = ["Bengaluru", "Mysuru", "Hubballi", "Mangaluru"]
for city in cities:
    if city == "Hubballi":
        print(f"Found {city}!")
        break
    print(city)
# Bengaluru
# Mysuru
# Found Hubballi!
```

## continue statement

Used to skip the current iteration of the loop and move on to the next one.

Eg: Skip a specific item in a list

```python
cities = ["Bengaluru", "Mysuru", "Hubballi", "Mangaluru"]
for city in cities:
    if city == "Hubballi":
        continue
    print(city)
# Bengaluru
# Mysuru
# Mangaluru
```

## enumerate() function

This function allows you to loop over a sequence and get both the index and the value of each item.

```python
cities = ["Bengaluru", "Mysuru", "Hubballi", "Mangaluru"]
for index, city in enumerate(cities):
    print(f"City {index + 1}: {city}")
# City 1: Bengaluru
# City 2: Mysuru
# City 3: Hubballi
# City 4: Mangaluru
```

## Using else with for loops

The `else` block runs when the loop finishes without a `break`.

```python
for city in cities:
    print(city)
else:
    print("No more cities!")
# Bengaluru
# Mysuru
# Hubballi
# Mangaluru
# No more cities!
```

---

## Practice Questions (for loops)

**Q. Real-life example: Distributing laddus**

```python
laddus = 5
friends = ["Rahul", "Raj", "Rajesh", "Raju"]

for friend in friends:
    if laddus > 0:
        print(f"{friend} gets a laddu!")
        laddus -= 1
    else:
        print("No laddus left!")
# Rahul gets a laddu!
# Raj gets a laddu!
# Rajesh gets a laddu!
# Raju gets a laddu!
# (with laddus = 3, Raju would get: No laddus left!)
```

**Q. Count vowels in a string:** write a program that counts how many vowels are in a given string using a for loop.

```python
text = input("Enter a string: ")
vowel_count = 0
vowels = "aeiouAEIOU"

for char in text:
    if char in vowels:
        vowel_count += 1

print("Number of vowels:", vowel_count)
# Enter a string: Hello World
# Number of vowels: 3
```

**Q. Sum of first n numbers (using while and for)**

Using while:

```python
n = 5
sum = 0
i = 1
while i <= n:
    sum += i
    i += 1
print("total sum =", sum)
# total sum = 15   (1+2+3+4+5)
```

Using for:

```python
n = 5
sum = 0
for i in range(1, n + 1):
    sum += i
print(sum)    # 15
```

**Q. Factorial of first n numbers**

Factorial of n is 1 * 2 * 3 * ... * n. Eg: factorial of 5 is 1 * 2 * 3 * 4 * 5 = 120

Using while:

```python
n = 5
fact = 1
i = 1
while i <= n:
    fact *= i
    i += 1
print("factorial =", fact)    # 120
```

Using for:

```python
n = 5
fact = 1
for i in range(1, n + 1):
    fact *= i
print("factorial =", fact)    # 120
```