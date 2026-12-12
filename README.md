# Python Syntax Guide
## From Most Useful to Least Used

A practical reference guide to Python syntax, covering the fundamentals, commonly used programming structures, advanced language features, and less frequently used syntax.

---

## Table of Contents

1. [Variables and Data Types](#1-variables-and-data-types)
2. [Operators](#2-operators)
3. [Strings and Formatting](#3-strings-and-formatting)
4. [Lists, Tuples, Sets, and Dictionaries](#4-lists-tuples-sets-and-dictionaries)
5. [Conditional Statements](#5-conditional-statements)
6. [Loops](#6-loops)
7. [Functions](#7-functions)
8. [List and Dictionary Comprehensions](#8-list-and-dictionary-comprehensions)
9. [Exception Handling](#9-exception-handling)
10. [Modules and Imports](#10-modules-and-imports)
11. [File Handling](#11-file-handling)
12. [Object-Oriented Programming](#12-object-oriented-programming)
13. [Lambda, Map, Filter, and Reduce](#13-lambda-map-filter-and-reduce)
14. [Iterators and Generators](#14-iterators-and-generators)
15. [Decorators](#15-decorators)
16. [Context Managers](#16-context-managers)
17. [Type Hints](#17-type-hints)
18. [Unpacking and Advanced Assignment](#18-unpacking-and-advanced-assignment)
19. [Pattern Matching](#19-pattern-matching)
20. [Async and Await](#20-async-and-await)
21. [Walrus Operator](#21-walrus-operator)
22. [Advanced and Less Common Syntax](#22-advanced-and-less-common-syntax)

---

# 1. Variables and Data Types

Variables store information and are fundamental to every Python program.

### Variable assignment

```python
name = "John"
age = 25
height = 1.80
is_active = True
```

### Basic data types

| Type | Description | Example |
|---|---|---|
| `int` | Integer | `10` |
| `float` | Decimal number | `10.5` |
| `str` | Text | `"Hello"` |
| `bool` | Boolean | `True` |
| `list` | Ordered, mutable collection | `[1, 2, 3]` |
| `tuple` | Ordered, immutable collection | `(1, 2, 3)` |
| `set` | Unique elements | `{1, 2, 3}` |
| `dict` | Key-value collection | `{"name": "John"}` |
| `None` | Absence of a value | `None` |

### Checking data types

```python
type(age)
isinstance(age, int)
```

### Multiple assignments

```python
x, y, z = 10, 20, 30

a = b = c = 0
```

### Constants

Python does not enforce constants, but uppercase names indicate values that should not be reassigned.

```python
PI = 3.14159
MAX_USERS = 100
```

---

# 2. Operators

Operators perform calculations, comparisons, and logical operations.

### Arithmetic operators

```python
a + b   # Addition
a - b   # Subtraction
a * b   # Multiplication
a / b   # Division
a // b  # Floor division
a % b   # Modulo
a ** b  # Exponentiation
```

### Comparison operators

```python
a == b  # Equal
a != b  # Not equal
a > b   # Greater than
a < b   # Less than
a >= b  # Greater than or equal
a <= b  # Less than or equal
```

### Logical operators

```python
and
or
not
```

Example:

```python
if age >= 18 and is_active:
    print("Access granted")
```

### Assignment operators

```python
x += 1
x -= 1
x *= 2
x /= 2
x //= 2
x %= 2
x **= 2
```

### Membership operators

```python
"name" in {"name": "John"}
10 not in [1, 2, 3]
```

### Identity operators

```python
a is b
a is not b
```

Use `is` primarily for identity comparisons, especially with `None`:

```python
if value is None:
    print("No value")
```

---

# 3. Strings and Formatting

Strings represent text and are among the most frequently used Python types.

### Creating strings

```python
name = "Python"
message = 'Hello World'
multiline = """This is
a multiline string."""
```

### String operations

```python
text = "Hello Python"

text.upper()
text.lower()
text.title()
text.capitalize()
text.strip()
text.replace("Python", "World")
text.split()
text.startswith("Hello")
text.endswith("Python")
text.find("Python")
```

### String concatenation

```python
first = "Hello"
second = "World"

result = first + " " + second
```

### f-strings (recommended)

```python
name = "Alice"
age = 25

message = f"My name is {name} and I am {age}."
```

Formatting numbers:

```python
price = 1234.5678

print(f"{price:.2f}")
print(f"{price:,.2f}")
print(f"{price:.2%}")
```

### String indexing and slicing

```python
text = "Python"

text[0]      # P
text[-1]     # n
text[0:3]    # Pyt
text[:3]     # Pyt
text[3:]     # hon
text[::-1]   # nohtyP
```

---

# 4. Lists, Tuples, Sets, and Dictionaries

These are Python's primary collection types.

## Lists

Mutable and ordered collections.

```python
numbers = [1, 2, 3, 4]

numbers.append(5)
numbers.insert(0, 0)
numbers.remove(3)
numbers.pop()
numbers.sort()
numbers.reverse()

len(numbers)
numbers[0]
numbers[-1]
```

## Tuples

Ordered and immutable collections.

```python
coordinates = (10, 20)

x = coordinates[0]
y = coordinates[1]
```

Tuple unpacking:

```python
x, y = (10, 20)
```

## Sets

Collections of unique elements.

```python
numbers = {1, 2, 3, 3}

numbers.add(4)
numbers.remove(2)
numbers.discard(10)

a = {1, 2, 3}
b = {3, 4, 5}

a | b  # Union
a & b  # Intersection
a - b  # Difference
a ^ b  # Symmetric difference
```

## Dictionaries

Key-value data structures.

```python
user = {
    "name": "Alice",
    "age": 25,
    "active": True
}
```

Accessing values:

```python
user["name"]
user.get("email", "Not available")
```

Modifying dictionaries:

```python
user["age"] = 26
user["email"] = "alice@example.com"

user.update({"active": False})
user.pop("email")
```

Iterating:

```python
for key, value in user.items():
    print(key, value)
```

Useful methods:

```python
user.keys()
user.values()
user.items()
user.copy()
user.clear()
```

---

# 5. Conditional Statements

Conditional statements control program execution.

### if, elif, else

```python
age = 20

if age >= 18:
    print("Adult")
elif age >= 13:
    print("Teenager")
else:
    print("Child")
```

### Nested conditions

```python
if age >= 18:
    if is_active:
        print("Authorized")
```

### Ternary conditional expression

```python
status = "Adult" if age >= 18 else "Minor"
```

### Truthy and falsy values

Falsy values include:

```python
False
None
0
0.0
""
[]
{}
set()
```

Example:

```python
if not users:
    print("No users found")
```

---

# 6. Loops

Loops execute code repeatedly.

## For loops

```python
for number in [1, 2, 3]:
    print(number)
```

### range()

```python
for i in range(5):
    print(i)

for i in range(1, 10, 2):
    print(i)
```

### enumerate()

Access both index and value.

```python
names = ["Alice", "Bob", "Charlie"]

for index, name in enumerate(names):
    print(index, name)
```

### zip()

Iterate through multiple collections simultaneously.

```python
names = ["Alice", "Bob"]
ages = [25, 30]

for name, age in zip(names, ages):
    print(name, age)
```

## While loops

```python
count = 0

while count < 5:
    print(count)
    count += 1
```

## Loop control

```python
break       # Exit loop
continue    # Skip current iteration
pass        # Do nothing
```

### Loop else

```python
for number in range(5):
    if number == 10:
        break
else:
    print("Loop completed without break")
```

---

# 7. Functions

Functions organize reusable code.

### Basic function

```python
def greet():
    print("Hello!")
```

Calling:

```python
greet()
```

### Parameters and arguments

```python
def greet(name):
    print(f"Hello, {name}")

greet("Alice")
```

### Return values

```python
def add(a, b):
    return a + b

result = add(10, 20)
```

### Default parameters

```python
def greet(name="Guest"):
    return f"Hello, {name}"
```

### Keyword arguments

```python
def create_user(name, age):
    return {"name": name, "age": age}

user = create_user(age=25, name="Alice")
```

### *args

Accepts a variable number of positional arguments.

```python
def calculate_sum(*numbers):
    return sum(numbers)

calculate_sum(1, 2, 3, 4)
```

### **kwargs

Accepts a variable number of keyword arguments.

```python
def create_profile(**details):
    return details

create_profile(name="Alice", age=25)
```

### Scope

```python
global_variable = 10

def example():
    local_variable = 20
    return local_variable
```

### Lambda functions

```python
square = lambda x: x ** 2

print(square(5))
```

---

# 8. List and Dictionary Comprehensions

Comprehensions provide concise ways to create collections.

### List comprehension

```python
squares = [x ** 2 for x in range(10)]
```

With conditions:

```python
even_numbers = [
    x for x in range(20)
    if x % 2 == 0
]
```

### Dictionary comprehension

```python
squares = {
    x: x ** 2
    for x in range(5)
}
```

### Set comprehension

```python
unique_lengths = {
    len(word)
    for word in ["Python", "Java", "C"]
}
```

### Nested comprehensions

```python
matrix = [
    [1, 2],
    [3, 4]
]

flattened = [
    value
    for row in matrix
    for value in row
]
```

---

# 9. Exception Handling

Exception handling prevents unexpected errors from crashing programs.

### try and except

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
```

### Multiple exceptions

```python
try:
    number = int(input("Enter a number: "))
except (ValueError, TypeError):
    print("Invalid input")
```

### else and finally

```python
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Error")
else:
    print("Success")
finally:
    print("Execution finished")
```

### Raising exceptions

```python
def validate_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
```

### Custom exceptions

```python
class InvalidUserError(Exception):
    pass
```

---

# 10. Modules and Imports

Modules allow code to be organized and reused.

### Importing modules

```python
import math
import os
import sys
import json
```

### Importing specific functions

```python
from math import sqrt, pi
```

### Aliases

```python
import numpy as np
import pandas as pd
```

### Import everything

```python
from math import *
```

Generally avoid wildcard imports because they can introduce naming conflicts.

### Main execution guard

```python
def main():
    print("Application started")

if __name__ == "__main__":
    main()
```

---

# 11. File Handling

Python provides built-in functionality for reading and writing files.

### Opening files

```python
file = open("data.txt", "r")
content = file.read()
file.close()
```

### Context manager (recommended)

```python
with open("data.txt", "r", encoding="utf-8") as file:
    content = file.read()
```

### Reading files

```python
file.read()
file.readline()
file.readlines()
```

### Writing files

```python
with open("data.txt", "w", encoding="utf-8") as file:
    file.write("Hello Python")
```

Modes:

| Mode | Purpose |
|---|---|
| `r` | Read |
| `w` | Write, overwrite |
| `a` | Append |
| `x` | Create, fail if exists |
| `b` | Binary |
| `t` | Text |
| `+` | Read and write |

### JSON handling

```python
import json

data = {"name": "Alice", "age": 25}

with open("data.json", "w") as file:
    json.dump(data, file, indent=4)

with open("data.json", "r") as file:
    loaded_data = json.load(file)
```

---

# 12. Object-Oriented Programming

Python supports object-oriented programming through classes and objects.

### Creating a class

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age

    def greet(self):
        return f"Hello, {self.name}"
```

### Creating objects

```python
person = Person("Alice", 25)

print(person.name)
print(person.greet())
```

### Inheritance

```python
class Employee(Person):
    def __init__(self, name, age, salary):
        super().__init__(name, age)
        self.salary = salary
```

### Class attributes

```python
class User:
    platform = "Python"

    def __init__(self, name):
        self.name = name
```

### Class methods

```python
class User:
    count = 0

    @classmethod
    def get_count(cls):
        return cls.count
```

### Static methods

```python
class Calculator:
    @staticmethod
    def add(a, b):
        return a + b
```

### Properties

```python
class Product:
    def __init__(self, price):
        self._price = price

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):
        if value < 0:
            raise ValueError("Price cannot be negative")
        self._price = value
```

### Special methods (dunder methods)

```python
__init__()   # Initialization
__str__()    # Human-readable representation
__repr__()   # Developer representation
__len__()    # Length
__eq__()     # Equality
__add__()    # Addition
__iter__()   # Iteration
__next__()   # Next element
```

---

# 13. Lambda, Map, Filter, and Reduce

Functional programming tools are useful for transforming and processing data.

### map()

Apply a function to every element.

```python
numbers = [1, 2, 3, 4]

squares = list(map(lambda x: x ** 2, numbers))
```

### filter()

Filter elements based on a condition.

```python
even = list(filter(lambda x: x % 2 == 0, numbers))
```

### reduce()

Combine elements into a single result.

```python
from functools import reduce

total = reduce(lambda a, b: a + b, numbers)
```

For simple summation, prefer the built-in `sum()`.

### sorted()

```python
numbers = [5, 2, 8, 1]

sorted_numbers = sorted(numbers)
descending = sorted(numbers, reverse=True)
```

Sorting by a key:

```python
users = [
    {"name": "Alice", "age": 25},
    {"name": "Bob", "age": 20}
]

users.sort(key=lambda user: user["age"])
```

---

# 14. Iterators and Generators

Iterators provide sequential access to elements without requiring an entire collection in memory.

### iter() and next()

```python
numbers = [1, 2, 3]

iterator = iter(numbers)

next(iterator)
next(iterator)
next(iterator)
```

### Generator functions

Use `yield` instead of `return`.

```python
def count_up_to(n):
    for number in range(1, n + 1):
        yield number

for number in count_up_to(5):
    print(number)
```

### Generator expressions

```python
squares = (x ** 2 for x in range(10))
```

Generators are especially useful for large datasets and streaming operations.

---

# 15. Decorators

Decorators modify or extend function behavior without changing the original function implementation.

### Basic decorator

```python
def my_decorator(func):
    def wrapper():
        print("Before execution")
        func()
        print("After execution")

    return wrapper

@my_decorator
def greet():
    print("Hello")

greet()
```

### Decorators with arguments

```python
from functools import wraps

def logger(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        print(f"Executing {func.__name__}")
        return func(*args, **kwargs)

    return wrapper
```

### Common built-in decorators

```python
@property
@staticmethod
@classmethod
@functools.wraps
```

---

# 16. Context Managers

Context managers manage resources and guarantee cleanup operations.

### Using with

```python
with open("data.txt", "r") as file:
    content = file.read()
```

### Creating a context manager

```python
from contextlib import contextmanager

@contextmanager
def managed_resource():
    print("Opening resource")
    try:
        yield
    finally:
        print("Closing resource")

with managed_resource():
    print("Using resource")
```

---

# 17. Type Hints

Type hints improve readability, documentation, and static analysis.

### Basic annotations

```python
name: str = "Alice"
age: int = 25
price: float = 10.5
active: bool = True
```

### Function annotations

```python
def add(a: int, b: int) -> int:
    return a + b
```

### Collections

```python
names: list[str] = ["Alice", "Bob"]

ages: dict[str, int] = {
    "Alice": 25
}

coordinates: tuple[int, int] = (10, 20)

unique_ids: set[int] = {1, 2, 3}
```

### Optional values

```python
def find_user(user_id: int) -> str | None:
    if user_id == 1:
        return "Alice"
    return None
```

### Union types

```python
def process(value: int | str) -> None:
    print(value)
```

### Generic types

```python
from typing import TypeVar

T = TypeVar("T")

def first(items: list[T]) -> T:
    return items[0]
```

---

# 18. Unpacking and Advanced Assignment

Python supports elegant assignment operations.

### Sequence unpacking

```python
a, b, c = [1, 2, 3]
```

### Extended unpacking

```python
first, *middle, last = [1, 2, 3, 4, 5]
```

### Swapping variables

```python
a, b = b, a
```

### Dictionary unpacking

```python
user = {"name": "Alice"}
details = {"age": 25}

combined = {**user, **details}
```

### Function argument unpacking

```python
def add(a, b):
    return a + b

numbers = [10, 20]

add(*numbers)
```

```python
def greet(name, age):
    print(name, age)

user = {"name": "Alice", "age": 25}

greet(**user)
```

---

# 19. Pattern Matching

Structural pattern matching was introduced in Python 3.10.

### Basic match/case

```python
command = "start"

match command:
    case "start":
        print("Starting")
    case "stop":
        print("Stopping")
    case _:
        print("Unknown command")
```

### Matching multiple values

```python
match status:
    case 200 | 201:
        print("Success")
    case 400 | 404:
        print("Client error")
    case _:
        print("Other status")
```

### Matching structures

```python
point = (10, 20)

match point:
    case (0, 0):
        print("Origin")
    case (x, y):
        print(f"Coordinates: {x}, {y}")
```

---

# 20. Async and Await

Asynchronous programming allows concurrent execution of I/O-bound operations.

### Async function

```python
async def greet():
    print("Hello")
```

### Await

```python
import asyncio

async def main():
    await asyncio.sleep(1)
    print("Finished")

asyncio.run(main())
```

### Concurrent execution

```python
import asyncio

async def task(number):
    await asyncio.sleep(1)
    return number

async def main():
    results = await asyncio.gather(
        task(1),
        task(2),
        task(3)
    )

    print(results)

asyncio.run(main())
```

### Async iteration

```python
async for item in async_iterator:
    print(item)
```

### Async context managers

```python
async with async_resource() as resource:
    await resource.process()
```

---

# 21. Walrus Operator

The walrus operator `:=` assigns a value within an expression.

### Example

```python
if (length := len("Python")) > 5:
    print(length)
```

### While loop

```python
while (line := input("Enter text: ")) != "exit":
    print(line)
```

Use it when it makes code clearer, not merely to reduce the number of lines.

---

# 22. Advanced and Less Common Syntax

These features are useful in specialized programming scenarios.

## 22.1 Match unpacking with starred expressions

```python
first, *remaining = range(10)
```

## 22.2 Raw strings

Useful for regular expressions and file paths.

```python
path = r"C:\Users\Alice\Documents"
```

## 22.3 Bytes

Used for binary data.

```python
data = b"Hello"

data.decode("utf-8")
```

## 22.4 F-strings with debugging syntax

```python
name = "Alice"

print(f"{name=}")
```

## 22.5 Numeric separators

```python
million = 1_000_000
binary = 0b1010_1010
```

## 22.6 Ellipsis

```python
...
```

Often used as a placeholder in code, stubs, and certain advanced APIs.

## 22.7 Assertions

```python
assert age >= 0, "Age must be positive"
```

Assertions are intended for internal debugging and invariants, not user-input validation.

## 22.8 Nonlocal

Modifies a variable in an enclosing function scope.

```python
def outer():
    count = 0

    def inner():
        nonlocal count
        count += 1

    inner()
    return count
```

## 22.9 Global

Modifies a module-level variable.

```python
counter = 0

def increment():
    global counter
    counter += 1
```

## 22.10 Abstract base classes

```python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def make_sound(self):
        pass
```

## 22.11 Dataclasses

Reduce boilerplate when creating data-oriented classes.

```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int

user = User("Alice", 25)
```

## 22.12 Named tuples

```python
from typing import NamedTuple

class Point(NamedTuple):
    x: int
    y: int

point = Point(10, 20)
```

## 22.13 Slots

Control instance attribute storage and can reduce memory usage.

```python
class User:
    __slots__ = ("name", "age")

    def __init__(self, name, age):
        self.name = name
        self.age = age
```

## 22.14 Descriptor protocol

Used in advanced frameworks and libraries.

```python
class Descriptor:
    def __get__(self, instance, owner):
        return "Value"

    def __set__(self, instance, value):
        pass
```

## 22.15 Metaclasses

Control class creation.

```python
class Meta(type):
    def __new__(cls, name, bases, namespace):
        return super().__new__(cls, name, bases, namespace)

class MyClass(metaclass=Meta):
    pass
```

## 22.16 Operator overloading

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __add__(self, other):
        return Vector(
            self.x + other.x,
            self.y + other.y
        )
```

## 22.17 Structural protocols

Define interfaces through typing.

```python
from typing import Protocol

class Drawable(Protocol):
    def draw(self) -> None:
        ...
```

## 22.18 Positional-only and keyword-only arguments

```python
def example(a, /, b, *, c):
    print(a, b, c)
```

- `a` is positional-only.
- `b` can be positional or keyword.
- `c` is keyword-only.

## 22.19 Type aliases

```python
type UserId = int
type UserData = dict[str, str]
```

The `type` statement requires Python 3.12 or later.

---

# 23. Python Best Practices

Knowing syntax is important, but writing maintainable Python is equally important.

### Naming conventions

| Element | Convention | Example |
|---|---|---|
| Variables | snake_case | `user_name` |
| Functions | snake_case | `calculate_total()` |
| Classes | PascalCase | `UserAccount` |
| Constants | UPPER_CASE | `MAX_SIZE` |
| Modules | snake_case | `data_processor.py` |
| Private attributes | Leading underscore | `_internal_value` |

### Recommended practices

1. Prefer readable code over unnecessarily compact expressions.
2. Use meaningful variable and function names.
3. Keep functions focused on a single responsibility.
4. Use f-strings for string formatting.
5. Prefer `with` for resource management.
6. Use comprehensions when they improve readability.
7. Catch specific exceptions instead of using bare `except`.
8. Use type hints in larger projects.
9. Follow PEP 8 conventions.
10. Write docstrings for reusable functions and classes.
11. Avoid unnecessary global variables.
12. Use virtual environments for project dependencies.

### Example of clean Python code

```python
def calculate_average(numbers: list[float]) -> float:
    """
    Calculate the average of a list of numbers.

    Args:
        numbers: A list of numeric values.

    Returns:
        The arithmetic mean.

    Raises:
        ValueError: If the list is empty.
    """
    if not numbers:
        raise ValueError("Cannot calculate average of an empty list")

    return sum(numbers) / len(numbers)


def main():
    values = [10, 20, 30, 40]

    average = calculate_average(values)

    print(f"Average: {average:.2f}")


if __name__ == "__main__":
    main()
```

---

# 24. Recommended Learning Order

For someone learning Python or using it professionally, the following progression is recommended:

| Priority | Topics | Importance |
|---|---|---|
| 1 | Variables, data types, operators | Essential |
| 2 | Strings and collections | Essential |
| 3 | Conditions and loops | Essential |
| 4 | Functions and arguments | Essential |
| 5 | Comprehensions | Very high |
| 6 | Exceptions | Very high |
| 7 | Modules and imports | Very high |
| 8 | File handling and JSON | Very high |
| 9 | OOP and classes | High |
| 10 | Iterators and generators | High |
| 11 | Lambda, map, filter, sorted | High |
| 12 | Type hints | High |
| 13 | Decorators and context managers | Intermediate |
| 14 | Async and await | Intermediate |
| 15 | Pattern matching | Intermediate |
| 16 | Advanced assignment and unpacking | Intermediate |
| 17 | Dataclasses and protocols | Advanced |
| 18 | Descriptors and metaclasses | Specialized |

**Important:** The ordering reflects general usefulness, not the order in which Python evaluates syntax. Actual priorities vary depending on whether you work in web development, automation, data science, machine learning, or software engineering.

---

# 25. Useful Python Resources

- [Official Python Documentation](https://docs.python.org/3/)
- [Python Tutorial](https://docs.python.org/3/tutorial/)
- [PEP 8 – Style Guide](https://peps.python.org/pep-0008/)
- [PEP 484 – Type Hints](https://peps.python.org/pep-0484/)
- [Real Python](https://realpython.com/)
- [Python Package Index (PyPI)](https://pypi.org/)

---

## Conclusion

Python has a relatively simple syntax, but it provides powerful programming capabilities.

The most productive approach is to master variables, collections, conditions, loops, functions, comprehensions, and exception handling before moving into object-oriented programming, asynchronous programming, decorators, and metaprogramming.

This README is intended to serve as both a learning roadmap and a practical Python syntax reference.
