# Chapter 1: Introduction to Python and Basics

Python is a high-level, interpreted programming language known for its simplicity and readability. It allows developers to write clear programs for both small and large-scale projects.

**Python is used for:**

- Web development
- Data Science and Machine Learning
- Automation
- Software development & more

**Python is popular because it is:**

- **Easy to learn:** the syntax is simple and very close to natural language
- **Community supported:** lots of tutorials, resources and libraries
- **Portable**
- **Versatile**
- **Cross-platform:** works on different operating systems (Windows, macOS, Linux, etc.)

Python is free and open source, a high-level language, developed by **Guido van Rossum**, and portable. File extension: `.py`

---

## Python Character Set

- **Letters:** A to Z, a to z
- **Digits:** 0-9
- **Special symbols:** `+ - * / % _ ,` etc.
- **Whitespaces:** blank space, tab, carriage return, newline, formfeed
- **Other characters:** Python can process all ASCII and Unicode characters as part of data or literals

---

## Basic Code Examples

### Code 1: Hello World

```python
print("Hello World")
# Output: Hello World
```

### Code 2: Write your name and age

```python
print("Rohan is my name.")
print("My age is 20")
# Printed on two different lines
```

OR

```python
print("Rohan is my name.", "My age is 20")
# Printed on the same line
```

### Code 3: Print any number

```python
print(23)
# Output: 23
```

### Code 4: Add two numbers

```python
print(35 + 23)
# Output: 58
```

Similarly `+`, `-`, `*`, `/`, `%` can be performed.

---

## Variables

A variable is a name given to a memory location in a program. (`variable = value`)

In maths, e.g. for a rectangle with sides `a` and `b`: `a = 2, b = 3`, where `a` and `b` are variables.

```python
name = "Rohan"   # assigning a str
age = 20         # assigning an int
price = 25.99    # assigning a float
```

Memory (conceptually): `age -> 20`, `price -> 25.99`, `name -> "Rohan"`

### Code 5: Variables

```python
name = "xyz"     # string values should be either in "" or ''
age = 20
price = 25.99

print(name)                  # xyz will be printed
print("My name is :", name)  # My name is : xyz
print("My age is :", age)    # My age is : 20
print("name")                # the word name will be printed (not the variable)
```

---

## Identifiers

An identifier is a user-defined name that uniquely identifies an entity within a system, such as a variable, function, class, etc.

### Rules for Identifiers

1. Identifiers can be a combination of uppercase and lowercase letters, digits or an underscore (`_`). So `myVariable`, `Variable_1`, `variable_for_print` are all valid Python identifiers.
2. An identifier cannot start with a digit. `variable1` is valid, `1variable` is not valid.
3. We can't use special symbols like `! # @ % $` etc. in our identifier.
4. Identifiers can be of any length.

---

## Data Types

- **Integers** => +ve, -ve, 0. Eg: `25, -25, 0`
- **String** => `"Rohan"`, `"Hello"`
- **Float** => decimal. Eg: `3.99, 2.5, 9.0`
- **Boolean** => `True` or `False` (T/F). `True` and `False` must be written so that **T** and **F** are capitals, or else error
- **None** => `a = None` (a will not store any value)

### Code 6: type function

```python
name = "Rohan"
age = 20
price = 25.99

print(type(name))    # <class 'str'>
print(type(age))     # <class 'int'>
print(type(price))   # <class 'float'>
```

Syntax: `print(type(x))`

### Code 7: type function

```python
age = 20
old = False
a = None

print(type(old))   # <class 'bool'>
print(type(a))     # <class 'NoneType'>
```

> **Note:** Python is case-sensitive, i.e. `Apple` and `apple` are not the same.

---

## Keywords

These are reserved words. Eg: `and`, `class`, `as`, `return`, `pass`, `or`, `break`, `True`, `False`, `None`, `except`, `lambda`, etc.

### Code 8: Print sum and difference

```python
# i)
a = 2
b = 5
sum = a + b
print(sum)    # 7

# ii)
a = 1000
b = 500
diff = a - b
print(diff)   # 500
```

> **Note:** Punctuators (a type of token) are symbols used to organize sentence structure in programming.
> Eg: `()`, `{}`, `@`, `[]`, `#` etc. (also `-=`, `+=`, `/=`, `*=`)
> Eg: `(a * b) + c`

Python is a typed language but it is **implicit** (dynamically typed), i.e. no need to mention the data type of the value of a variable. Eg: `name = "Rohan"` or `Age = 20`.

But in C++ and other explicit languages, we need to mention the datatype. Eg: `int age`, etc.

---

## Expression Execution

**String and numeric values can operate together with `*` (repetition)**

```python
A, B = 2, 3
Txt = "@"
print(2 * Txt * 3)
# Output: @@@@@@
```

**String and string can operate with `+` (concatenation)**

```python
A, B = "2", 3      # A = "2" is a string, but A = 2 is a number (int)
Txt = "@"
print((A + Txt) * B)
# ("2" + "@") * 3
# Output: 2@2@2@
```

**Numeric values can operate with all arithmetic operators**

```python
A, B = 2, 3
C = 4
print(A + B * C)
# Output: 14
```

**Arithmetic expression with integer and float will result in float**

```python
A, B = 10, 5.0
C = A * B
print(C)
# Output: 50.0
```

**Result of the division operator with two integers will be float**

```python
A, B = 1, 2
C = A / B
print(C)
# Output: 0.5
```

**Integer division with float and int will give int displayed as float**

```python
A, B = 1.5, 3
C = A // B
print(C, A / B)
# Output: 0.0 0.5
```

### Floor division (`//`)

- `floor` gives the closest integer which is less than or equal to the float value.
- Result of `A // B` is the same as `floor(A / B)`

```
floor(5.2)  -> 5
floor(0.9)  -> 0
floor(-5.2) -> -6
```

```python
A, B = 12, 5
C = A // B
print(C)   # 2    (12/5 = 2.4 -> 2)

A, B = -12, 5
C = A // B
print(C)   # -3   (-12/5 = -2.4 -> -3)
```

### Remainder (`%`)

In Python the sign of the remainder follows the **denominator**. The remainder is negative when the denominator is negative.

```python
A, B = -5, 2
C = A % B
print(C)   # 1

A, B = 5, 2
C = A % B
print(C)   # 1
```

| Numerator | Denominator | Remainder |
|-----------|-------------|-----------|
| +         | +           | +ve       |
| -         | +           | +ve       |
| +         | -           | -ve       |
| -         | -           | -ve       |

---

## Comments in Python

Comments are ignored by the Python interpreter and are used to explain the code or leave notes for yourself or others. They do not affect the execution of the program.

**Single-line comments** start with `#`

```python
# Rohan's Code
# My first Code, etc.
```

**Multi-line comments** can be written using triple quotes (`""" """` or `''' '''`) at the beginning and ending. These are often used to write detailed explanations or temporarily block sections of code.

```python
"""
This is
a multi-line
comment
"""

#print("Hello")   # won't be printed
print("World")     # will be printed
```

Comments are shown in green colour in the editor.

---

## Escape Sequences

Special characters in strings that start with a backslash (`\`). They are used to represent certain special characters.

- `\n` : New line
- `\t` : Tab space
- `\\` : Backslash

```python
print("Hello\nWorld")
# Hello
# World

print("Hello\t Python")
# Hello    Python
```

---

## Input in Python

The `input()` statement is used to accept values (using keyboard) from the user.

```python
name = input("Enter your name")
```

**String input**

```python
name = input("name : ")
```

### Code 9

```python
name = input("name : ")
print(name)
# name : Rohan
# Output: Rohan
```

**Int input**

```python
age = int(input("age : "))
```

**Float input**

```python
price = float(input("price : "))
```

### Code 10: Taking input from user and printing it

```python
name = input("name : ")
age = int(input("age : "))
price = float(input("price : "))

print("My name is ", name, "and I am", age, "years old")
# name : Rohan
# age : 20
# price : 100
# My name is Rohan and I am 20 years old
```

---

## Output in Python

The `print()` function is used to display output to the console. You can use it to display text, variables, or results of expressions.

```python
print("Hello World")
```

---

## Assigning Values to Multiple Variables

```python
x, y, z = 10, 20, 30     # assign values to multiple variables in a single line
print(x)   # output: 10
print(y)   # output: 20
print(z)   # output: 30

x = y = z = 100          # assign the same value to multiple variables in one line
print(x, y, z)   # output: 100 100 100
```

## Variable Reassignment

You can change the value of a variable at any point in your program.

```python
x = 5
print(x)   # output: 5

x = 10
print(x)   # output: 10
```

---

## Operators

An operator is a symbol that performs a certain operation between operands. In `a + b`, `+` is the operator and `a`, `b` are operands.

### Types of Operators in Python

| Operator (type)                   | Operators                                   |
|-----------------------------------|---------------------------------------------|
| Arithmetic operators              | `+`, `-`, `*`, `/`, `%`, `**`               |
| Relational / Comparison operators | `==`, `!=`, `>`, `<`, `>=`, `<=`            |
| Assignment operators              | `=`, `+=`, `-=`, `*=`, `%=`, `**=`          |
| Logical operators                 | `and`, `or`, `not`                          |
| Membership operators              | `in`, `not in`                              |
| Identity operators                | `is`, `is not`                              |
| Bitwise operators                 | `&` (AND), `\|` (OR), `^` (XOR), `<<`, `>>` |

### 1. Arithmetic Operators

```python
a = 15   # variables
b = 4

print("Addition :", a + b)
print("Subtraction :", a - b)
print("Multiplication :", a * b)
print("Division :", a / b)
print("Floor Division :", a // b)
print("Modulus :", a % b)
print("Exponentiation :", a ** b)
```

Output:

```
Addition : 19
Subtraction : 11
Multiplication : 60
Division : 3.75
Floor Division : 3
Modulus : 3
Exponentiation : 50625
```

`a ** b` = a^b, so 15^4 = 50625

### 2. Relational / Comparison Operators

```python
a = 13
b = 33

print(a > b)    # False
print(a < b)    # True
print(a == b)   # False
print(a != b)   # True
print(a >= b)   # False
print(a <= b)   # True
```

### 3. Assignment Operators

```python
a = 10
b = a
print(b)    # 10

b += a
print(b)    # 20

b -= a
print(b)    # 10

b *= a
print(b)    # 100

b <<= a
print(b)    # 102400
```

### 4. Logical Operators

Used to combine conditional statements.

Precedence of logical operators in Python: **`not` > `and` > `or`**

```python
a = True
b = False

print(a and b)   # False
print(a or b)    # True
print(not a)     # False
```

Truth tables:

| A | B | A AND B | A OR B |
|---|---|---------|--------|
| T | T | T       | T      |
| T | F | F       | T      |
| F | T | F       | T      |
| F | F | F       | F      |

| A | NOT A |
|---|-------|
| T | F     |
| F | T     |

### 5. Membership Operators

- `in` -> True if value is found in the sequence
- `not in` -> True if value is not found in the sequence

```python
x = 24
y = 20
list = [10, 20, 30, 40, 50]   # (better to avoid naming a variable "list")

if (x not in list):
    print("x is NOT present in given list")
else:
    print("x is present in given list")

if (y in list):
    print("y is present in given list")
else:
    print("y is NOT present in given list")

# Output:
# x is NOT present in given list
# y is present in given list
```

### 6. Identity Operators

- `is` -> True if the operands are identical
- `is not` -> True if the operands are not identical

```python
a = 10
b = 20
c = a

print(a is not b)   # True
print(a is c)       # True
```

### 7. Bitwise Operators

They act on bits and perform bit-by-bit operations. These are used to operate on binary numbers.

1. Bitwise NOT -> `~`
2. Bitwise Shift -> `<<`, `>>`
3. Bitwise AND -> `&`
4. Bitwise XOR -> `^`
5. Bitwise OR -> `|`
6. One's complement -> `~`

```python
a = 10
b = 4

print(a & b)    # 0
print(a | b)    # 14
print(~a)       # -11
print(a ^ b)    # 14
print(a >> 2)   # 2
print(a << 2)   # 40
```

**Note:**

1. `&` : Bitwise AND (sets each bit to 1 if both bits are 1)
2. `|` : Bitwise OR (sets each bit to 1 if one of the bits is 1)
3. `^` : Bitwise XOR (sets each bit to 1 if only one of the bits is 1)
4. `~` : Bitwise NOT (inverts all the bits)
5. `<<` : Left shift (shifts bits to the left by a specified number of positions)
6. `>>` : Right shift (shifts bits to the right by a specified number of positions)

---

## Practice

### 1) True or False

| # | Statement | Answer |
|---|-----------|--------|
| i | `#` is a symbol used in Python for single-line comment | True |
| ii | `2ndName` is an invalid identifier in Python (identifiers cannot start with a number) | True |
| iii | `**` is a valid arithmetic operator in Python (`a ** b` => a^b) | True |
| iv | `in` is a logical operator in Python (`in` is a membership operator; `and`, `or`, `not` are logical operators) | False |
| v | Variable declaration is implicit in Python (`age = 20` and not `age int 20`) | True |

### 2) Consider the given expression: `not True and False or True`

Which of the following will be the correct output if the given expression is evaluated?

A) True  B) False

**Ans:** Operator precedence: `not` > `and` > `or`

```
(not True) and False or True
(False and False) or True
False or True
True
```

**Answer: A) True**

### 3) Arithmetic Practice

Write a Python program that performs basic arithmetic operations (addition, subtraction, multiplication, division) on two numbers. Define the two numbers as variables within the code and print the results for each operation.

```python
a = 10
b = 3

add = a + b
sub = a - b
multiplication = a * b
division = a / b   # division gives float result

print("Numbers :", a, "and", b)           # Numbers : 10 and 3
print("Addition :", add)                  # Addition : 13
print("Subtraction :", sub)               # Subtraction : 7
print("Multiplication :", multiplication) # Multiplication : 30
print("Division :", division)             # Division : 3.3333
print("Modulus :", a % b)                 # Modulus : 1
print("Exponentiation :", a ** b)         # Exponentiation : 1000
```

### 4) Swap two variables

Write a Python program that swaps the values of two variables with and without using a third variable.

**Method 1: Swap using a third variable**

```python
x = 10
y = 20
print("Before swapping: x =", x, ", y =", y)

temp = x      # use a third variable name, "temp" meaning temporary variable
x = y
y = temp

print("After swapping (with third variable): x =", x, ", y =", y)
# Before swapping: x = 10 , y = 20
# After swapping (with third variable): x = 20 , y = 10
```

**Method 2: Swap without using a third variable**

```python
a = 10
b = 20
print("Before swapping : a =", a, ", b =", b)

a = a + b
b = a - b
a = a - b

print("After swapping (without third variable): a =", a, ", b =", b)
# Before swapping : a = 10 , b = 20
# After swapping (without third variable): a = 20 , b = 10
```