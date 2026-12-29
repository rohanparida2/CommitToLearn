# Ch-6 : Functions and Recursion
"""
A function is a reusable block of code that performs a specific
task when called. Functions are useful to organize code, make it
reusable, and reduce redundancy.
"""

# Defining a function
"""
Syntax:
    def function_name(parameters):
        Block of code
"""

def greet():
    print("Hello! Welcome to the python course.")

greet()


# Function Parameters
"""
Parameters are variables used to pass data into a function.
"""

def greet_user(name):
    print(f"Hello, {name}! Welcome to the python course.")

greet_user("Anand")


# Returning Values from a Function
"""
A function can return a value using the return keyword, which
allows the output of the function to be reused elsewhere.
Here a, b are parameters and 10, 20 are arguments.
"""

def add_numbers(a, b):
    return a + b

result = add_numbers(10, 20)
print("The sum is:", result)


# Q. Average of 3 numbers using functions
def calc_avg(a, b, c):
    sum = a + b + c
    avg = sum / 3
    print(avg)
    return avg

calc_avg(98, 92, 93)
calc_avg(79, 17, 26)
calc_avg(32, 44, 58)


# Default Parameter Values
"""
You can define a default value for a parameter, which is used if
no argument is passed when the function is called.
"""

def greet(name="Student"):
    print(f"Hello, {name}! Welcome to the Python course.")

greet()
greet("Geetha")


# Local and Global Variables
"""
- Local variables are defined inside a function and are only
  accessible within that function.
- Global variables are defined outside all functions and are
  accessible from anywhere in the code.
"""

name = "Global Name"
def greet():
    name = "Local Name"
    print(name)

greet()
print(name)


# Arguments and its types
"""
Arguments are the values we pass inside the parentheses of a
function call.
"""

# 1. Keyword Arguments
def display_info(name, age):
    print(f"Name: {name}, Age: {age}")

display_info(age=25, name="kishore")

# 2. Variable-length Arguments
"""
You can use *args and **kwargs to accept a variable number of
arguments in a function.
"""

# Using *args
def total_sum(*numbers):
    result = 0
    for num in numbers:
        result += num
    return result

print(total_sum(1, 2, 3, 4))

# Using **kwargs
def student(**details):
    for key, value in details.items():
        print(f"{key}: {value}")

student(name="Anand", age=22, course="Python")


# Practice Questions
"""
Q. WAP to find the product of 2 numbers using functions.
"""

# Method 1
def cal_prod(a=4, b=2):
    print(a * b)
    return a * b

cal_prod()
"""
No need to give arguments if they're already assigned to parameters.
"""

# Method 2
def cal_prod(a, b=2):
    print(a * b)
    return a * b

cal_prod(1)

"""
But this gives an error:
    def cal_prod(a=2, b):
        print(a * b)
        return a * b
    cal_prod(1)
Error: non-default argument follows default argument
"""

# Method 3
def cal_prod(b, a=2):
    print(a * b)
    return a * b

cal_prod(1)


# Q. Length of a list
cities = ["delhi", "gurgaon", "noida", "pune", "mumbai", "chennai"]
heroes = ["thor", "iron man", "captain america", "shaktiman"]

def print_len(list):
    print(len(list))

print_len(cities)
print_len(heroes)


# Q. Print list elements in a single line
def print_list(list):
    for item in list:
        print(item, end=" ")
    print()

print_list(cities)
print_list(heroes)


# Q. Factorial of n
# Normal method
n = 5
fact = 1
for i in range(1, n + 1):
    fact *= i
print(fact)

# Using function
def cal_fact(n):
    fact = 1
    for i in range(1, n + 1):
        fact *= i
    print(fact)

cal_fact(5)


# Q. Convert USD to INR
"""
1 USD = 88.10 INR
2 USD = 176.2 INR
"""

def converter(usd_val):
    inr_val = usd_val * 88.10
    print(usd_val, "USD =", inr_val, "INR")

converter(1)
converter(75)


# Q. Odd or Even
def odd_or_even(number):
    if number % 2 == 0:
        print("EVEN")
    else:
        print("ODD")

odd_or_even(5)
odd_or_even(10)


# Q. Largest of two numbers
def largest_of_two(a, b):
    if a > b:
        return a
    else:
        return b

print(largest_of_two(10, 20))


# Built-in vs User-defined Functions
"""
Built-in functions:
- Already provided by Python
- No need to define them
- Limited to what Python gives
- Eg: print(), len(), type(), range(), max(), min(),
  sum(), abs(), round(), sorted(), input(), etc.

User-defined functions:
- Written by the programmer
- Must be defined before use
- Fully customizable
- Eg: def greet(): ...
"""


# Lambda Functions
"""
A lambda function is a small anonymous function that can take any
number of arguments but has only one expression.
Syntax: lambda arguments: expression
"""

double = lambda x: x * 2
print(double(5))


# Recursion
"""
Recursion occurs when a function calls itself. It's used to solve
problems that can be broken down into smaller, similar problems.
"""

# Print n to 1 backwards
def show(n):
    if (n == 0):
        return
    print(n)
    show(n - 1)

show(5)
"""
n == 0 is the base case (recursion stops here).
"""

# Return n!
"""
0! = 1
1! = 1
n! = n x (n-1)!
3! = 3 x 2!
So, fact(n) = n * fact(n-1)
"""

def fact(n):
    if (n == 0 or n == 1):
        return 1
    else:
        return n * fact(n - 1)

print(fact(6))


# Q. Recursive sum of first n natural numbers
def calc_sum(n):
    if (n == 0):
        return 0
    return calc_sum(n - 1) + n

sum = calc_sum(5)
print(sum)


# Q. Recursively print all elements in a list
"""
Hint: use list and index as parameters.
"""

def print_list(list, idx=0):
    if (idx == len(list)):
        return
    print(list[idx])
    print_list(list, idx + 1)

fruits = ["mango", "litchi", "apple", "banana"]
print_list(fruits)


# Nested Functions
"""
A nested function is a function defined inside another function.
The inner function is only accessible within the outer function,
allowing for more modular and controlled code execution.
"""

def outer_function(name):
    def inner_function():
        print(f"Hello, {name}!")
    inner_function()

outer_function("Anand")


# Q. Sum and product using nested functions
def calculator(x, y):
    def add():
        return x + y
    def multiply():
        return x * y
    return add(), multiply()

sum_result, product_result = calculator(5, 3)
print("Sum:", sum_result)
print("Product:", product_result)


# Q. Power Function Generator
def power_function(base):
    def exponent(power):
        return base ** power
    return exponent

power_of_two = power_function(2)
power_of_three = power_function(3)
print("2^5 =", power_of_two(5))
print("3^4 =", power_of_three(4))