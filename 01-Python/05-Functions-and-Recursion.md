# Functions and Recursion

A **function** is a reusable block of code that performs a specific task when called. Functions organize code, make it reusable and reduce redundancy.

## 1. Defining a Function

```python
# Syntax
def function_name(parameters):
    # block of code
    pass
```

```python
def greet():                      # function definition
    print("Hello! Welcome to the Python course.")

greet()                           # function call
```

## 2. Function Parameters

Parameters are variables used to pass data into a function.

```python
def greet_user(name):
    print(f"Hello, {name}! Welcome to the Python course.")

greet_user("Anand")
```

## 3. Returning Values

The `return` keyword sends a value back so it can be reused elsewhere.

```python
def add_numbers(a, b):            # a, b are parameters
    return a + b

result = add_numbers(10, 20)      # 10, 20 are arguments
print("The sum is:", result)      # The sum is: 30
```

**Q. Find the average of 3 numbers.**

```python
def calc_avg(a, b, c):
    total = a + b + c
    avg = total / 3
    print(avg)
    return avg

calc_avg(98, 92, 93)    # 94.33...
calc_avg(79, 17, 26)    # 40.66...
calc_avg(32, 44, 58)    # 44.66...
```

## 4. Default Parameter Values

A default value is used when no argument is passed.

```python
def greet(name="Student"):
    print(f"Hello, {name}! Welcome to the Python course.")

greet()            # uses the default "Student"
greet("Geetha")    # uses the passed value
```

## 5. Local and Global Variables

- **Local variables** are defined inside a function and accessible only within it.
- **Global variables** are defined outside all functions and accessible anywhere in the code.

```python
name = "Global Name"

def greet():
    name = "Local Name"
    print(name)

greet()        # Local Name
print(name)    # Global Name
```

## 6. Arguments and Their Types

Arguments are the values passed inside the parentheses of a function call.

### Keyword Arguments

```python
def display_info(name, age):
    print(f"Name: {name}, Age: {age}")

display_info(age=25, name="Kishore")    # Name: Kishore, Age: 25
```

### Variable-length Arguments

`*args` and `**kwargs` accept a variable number of arguments.

```python
def total_sum(*numbers):
    result = 0
    for num in numbers:
        result += num
    return result

print(total_sum(1, 2, 3, 4))    # 10
```

```python
def student(**details):
    for key, value in details.items():
        print(f"{key}: {value}")

student(name="Anand", age=22, course="Python")
```

## 7. Practice Questions

### Product of two numbers

**Method 1: both parameters have defaults**

```python
def cal_prod(a=4, b=2):
    print(a * b)
    return a * b

cal_prod()     # 8
```

**Method 2: one default, at the end**

```python
def cal_prod(a, b=2):
    print(a * b)
    return a * b

cal_prod(1)    # 2, a gets 1
```

**This gives an error**, because a non-default parameter follows a default one:

```python
def cal_prod(a=2, b):    # SyntaxError
    return a * b
```

**Method 3: order changed**

```python
def cal_prod(b, a=2):
    print(a * b)
    return a * b

cal_prod(1)    # 2, b gets 1
```

### Length of a list

```python
cities = ["delhi", "gurgaon", "noida", "pune", "mumbai", "chennai"]
heroes = ["thor", "iron man", "captain america", "shaktiman"]

def print_len(items):
    print(len(items))

print_len(cities)    # 6
print_len(heroes)    # 4
```

### List elements in a single line

```python
def print_list(items):
    for item in items:
        print(item, end=" ")
    print()

print_list(cities)
print_list(heroes)
```

### Factorial of n

```python
# Without a function
n = 5
fact = 1
for i in range(1, n + 1):
    fact *= i
print(fact)    # 120

# With a function
def cal_fact(n):
    fact = 1
    for i in range(1, n + 1):
        fact *= i
    print(fact)

cal_fact(5)    # 120
```

### Convert USD to INR

Rate used: 1 USD = 88.10 INR

```python
def converter(usd_val):
    inr_val = usd_val * 88.10
    print(usd_val, "USD =", inr_val, "INR")

converter(1)
converter(75)
```

### Odd or even

```python
def odd_or_even(number):
    if number % 2 == 0:
        print("EVEN")
    else:
        print("ODD")

odd_or_even(5)     # ODD
odd_or_even(10)    # EVEN
```

### Largest of two numbers

```python
def largest_of_two(a, b):
    if a > b:
        return a
    else:
        return b

print(largest_of_two(10, 20))    # 20
```

## 8. Built-in vs User-defined Functions

| Built-in functions | User-defined functions |
|---|---|
| Already provided by Python | Written by the programmer |
| No need to define them | Must be defined before use |
| Limited to what Python gives | Fully customizable |
| `print()`, `len()`, `type()`, `range()`, `max()`, `min()`, `sum()`, `abs()`, `round()`, `sorted()`, `input()` | `def greet(): ...` |

## 9. Lambda Functions

A lambda is a small anonymous function that can take any number of arguments but has only one expression.

**Syntax:** `lambda arguments: expression`

```python
double = lambda x: x * 2
print(double(5))    # 10
```

## 10. Recursion

Recursion occurs when a function calls itself. It solves problems that can be broken into smaller, similar problems.

### Print n to 1

```python
def show(n):
    if n == 0:          # base case: recursion stops here
        return
    print(n)
    show(n - 1)

show(5)    # 5 4 3 2 1, one per line
```

### Factorial using recursion

- 0! = 1 and 1! = 1
- n! = n × (n-1)!, for example 3! = 3 × 2!

```python
def fact(n):
    if n == 0 or n == 1:
        return 1
    else:
        return n * fact(n - 1)

print(fact(6))    # 720
```

### Sum of first n natural numbers

```python
def calc_sum(n):
    if n == 0:
        return 0
    return calc_sum(n - 1) + n

print(calc_sum(5))    # 15
```

### Print all elements of a list

Hint: use the list and an index as parameters.

```python
def print_list(items, idx=0):
    if idx == len(items):
        return
    print(items[idx])
    print_list(items, idx + 1)

fruits = ["mango", "litchi", "apple", "banana"]
print_list(fruits)
```

## 11. Nested Functions

A nested function is defined inside another function. It is accessible only within the outer function, which makes code more modular and controlled.

```python
def outer_function(name):
    def inner_function():
        print(f"Hello, {name}!")
    inner_function()

outer_function("Anand")    # Hello, Anand!
```

### Sum and product using nested functions

```python
def calculator(x, y):
    def add():
        return x + y

    def multiply():
        return x * y

    return add(), multiply()

sum_result, product_result = calculator(5, 3)
print("Sum:", sum_result)            # 8
print("Product:", product_result)    # 15
```

### Power function generator

```python
def power_function(base):
    def exponent(power):
        return base ** power
    return exponent

power_of_two = power_function(2)
power_of_three = power_function(3)
print("2^5 =", power_of_two(5))      # 32
print("3^4 =", power_of_three(4))    # 81
```