# Python Learning Project - Comprehensive API Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Getting Started](#getting-started)
3. [Core Data Types](#core-data-types)
4. [Built-in Functions](#built-in-functions)
5. [Custom Functions](#custom-functions)
6. [Object-Oriented Programming](#object-oriented-programming)
7. [Control Flow](#control-flow)
8. [Examples and Usage](#examples-and-usage)
9. [Advanced Topics](#advanced-topics)

## Project Overview

This project is a comprehensive Python learning resource implemented as Jupyter notebooks. It covers fundamental Python concepts from basic data types to object-oriented programming, providing hands-on examples and exercises.

### Project Structure

- **01_Basics.ipynb**: Python keywords, identifiers, and basic concepts
- **02_Numbers.ipynb**: Numeric data types and operations
- **02_Taking Input.ipynb**: User input handling
- **03 - Strings.ipynb**: String manipulation and methods
- **04 - Lists.ipynb**: List operations and methods
- **05 - Dictionaries.ipynb**: Dictionary operations
- **06 - Tuples.ipynb**: Tuple operations
- **07 - Sets.ipynb**: Set operations
- **Functions.ipynb**: Function definition and usage
- **ObjectOrientedProgramming.ipynb**: Classes, objects, and inheritance
- **Built_In fnxs.ipynb**: Built-in functions and their usage
- **classes.ipynb**: Additional class examples

## Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook

### Installation and Setup

1. Navigate to the project directory
2. Open command prompt in the folder
3. Type `jupyter notebook` to launch the notebooks
4. Select any notebook to begin learning

### Basic Usage

```python
# Example: Running a simple Python program
print("Hello, Python!")
```

## Core Data Types

### Numeric Types

#### Integer (`int`)
- **Description**: Whole numbers without decimal points
- **Immutable**: Yes
- **Examples**:
```python
age = 25
count = -10
```

#### Float (`float`)
- **Description**: Numbers with decimal points
- **Immutable**: Yes
- **Examples**:
```python
price = 29.99
temperature = -5.5
```

#### Complex (`complex`)
- **Description**: Numbers with real and imaginary parts
- **Immutable**: Yes
- **Examples**:
```python
z = 3 + 4j
```

### String (`str`)

#### Properties
- **Ordered**: Yes
- **Immutable**: Yes
- **Indexable**: Yes

#### Key Methods

##### `str.lower()`
```python
text = "HELLO"
result = text.lower()  # Returns: "hello"
```

##### `str.upper()`
```python
text = "hello"
result = text.upper()  # Returns: "HELLO"
```

##### `str.strip()`
```python
text = "  hello  "
result = text.strip()  # Returns: "hello"
```

### List (`list`)

#### Properties
- **Ordered**: Yes
- **Mutable**: Yes
- **Indexable**: Yes
- **Allows Duplicates**: Yes

#### Key Methods

##### `list.append(item)`
- **Description**: Adds an item to the end of the list
- **Parameters**: 
  - `item`: Any object to add
- **Returns**: None (modifies list in-place)
- **Example**:
```python
fruits = ['apple', 'banana']
fruits.append('orange')
# Result: ['apple', 'banana', 'orange']
```

##### `list.insert(index, item)`
- **Description**: Inserts an item at a specific position
- **Parameters**:
  - `index` (int): Position to insert at
  - `item`: Object to insert
- **Returns**: None
- **Example**:
```python
numbers = [1, 2, 4]
numbers.insert(2, 3)
# Result: [1, 2, 3, 4]
```

##### `list.remove(item)`
- **Description**: Removes the first occurrence of an item
- **Parameters**:
  - `item`: Item to remove
- **Returns**: None
- **Raises**: ValueError if item not found
- **Example**:
```python
colors = ['red', 'blue', 'green', 'blue']
colors.remove('blue')
# Result: ['red', 'green', 'blue']
```

##### `list.count(item)`
- **Description**: Returns the number of times an item appears
- **Parameters**:
  - `item`: Item to count
- **Returns**: int
- **Example**:
```python
numbers = [1, 2, 2, 3, 2]
count = numbers.count(2)  # Returns: 3
```

### Dictionary (`dict`)

#### Properties
- **Ordered**: Yes (Python 3.7+)
- **Mutable**: Yes
- **Key-Value Pairs**: Yes

#### Key Methods

##### `dict.get(key, default=None)`
- **Description**: Returns value for key, or default if key not found
- **Parameters**:
  - `key`: Key to look up
  - `default`: Value to return if key not found
- **Example**:
```python
person = {'name': 'John', 'age': 30}
name = person.get('name')  # Returns: 'John'
city = person.get('city', 'Unknown')  # Returns: 'Unknown'
```

##### `dict.keys()`
- **Description**: Returns a view of dictionary keys
- **Returns**: dict_keys object
- **Example**:
```python
person = {'name': 'John', 'age': 30}
keys = person.keys()  # Returns: dict_keys(['name', 'age'])
```

### Tuple (`tuple`)

#### Properties
- **Ordered**: Yes
- **Immutable**: Yes
- **Indexable**: Yes
- **Allows Duplicates**: Yes

#### Usage Examples
```python
coordinates = (10, 20)
rgb_color = (255, 128, 0)
```

### Set (`set`)

#### Properties
- **Unordered**: Yes
- **Mutable**: Yes
- **Unique Elements**: Yes

#### Key Methods

##### `set.add(item)`
- **Description**: Adds an item to the set
- **Parameters**:
  - `item`: Item to add
- **Example**:
```python
numbers = {1, 2, 3}
numbers.add(4)
# Result: {1, 2, 3, 4}
```

##### `set.union(other)`
- **Description**: Returns union of two sets
- **Parameters**:
  - `other`: Another set
- **Returns**: New set
- **Example**:
```python
set1 = {1, 2, 3}
set2 = {3, 4, 5}
result = set1.union(set2)  # Returns: {1, 2, 3, 4, 5}
```

## Built-in Functions

### `print(*objects, sep=' ', end='\n', file=sys.stdout, flush=False)`
- **Description**: Prints objects to the text stream file
- **Parameters**:
  - `*objects`: Objects to print
  - `sep`: Separator between objects
  - `end`: String appended after the last object
- **Example**:
```python
print("Hello", "World")  # Output: Hello World
print("Hello", "World", sep="-")  # Output: Hello-World
```

### `type(object)`
- **Description**: Returns the type of an object
- **Parameters**:
  - `object`: Object to check type of
- **Returns**: Type object
- **Example**:
```python
print(type(42))        # <class 'int'>
print(type("hello"))   # <class 'str'>
print(type([1, 2, 3])) # <class 'list'>
```

### `len(s)`
- **Description**: Returns the length of an object
- **Parameters**:
  - `s`: Sequence or collection
- **Returns**: int
- **Example**:
```python
print(len("hello"))     # 5
print(len([1, 2, 3]))   # 3
print(len({'a': 1}))    # 1
```

### `help(object)`
- **Description**: Invokes the built-in help system
- **Parameters**:
  - `object`: Object to get help for
- **Example**:
```python
help(list.append)  # Shows documentation for list.append method
```

## Custom Functions

### Function Definition Syntax

```python
def function_name(parameters):
    """Optional docstring"""
    # function body
    return value  # optional
```

### Function Examples from the Project

#### `greet_user()`
- **Description**: Displays a simple greeting message
- **Parameters**: None
- **Returns**: None
- **Example**:
```python
def greet_user():
    """Display a simple greeting."""
    print("Hello!")
    print("Welcome")

greet_user()
# Output:
# Hello!
# Welcome
```

#### `greet_user(username)`
- **Description**: Greets a specific user by name
- **Parameters**:
  - `username` (str): Name of the user to greet
- **Returns**: None
- **Example**:
```python
def greet_user(username):
    """Display a personalized greeting."""
    print(f"Hello, {username}!")

greet_user("Alice")  # Output: Hello, Alice!
```

#### `describe_pet(animal_type, pet_name)`
- **Description**: Describes a pet with its type and name
- **Parameters**:
  - `animal_type` (str): Type of the animal
  - `pet_name` (str): Name of the pet
- **Returns**: None
- **Example**:
```python
def describe_pet(animal_type, pet_name):
    """Display information about a pet."""
    print(f"I have a {animal_type}.")
    print(f"My {animal_type}'s name is {pet_name}.")

describe_pet("dog", "Buddy")
# Output:
# I have a dog.
# My dog's name is Buddy.
```

#### `get_formatted_name(first_name, last_name, middle_name='')`
- **Description**: Returns a formatted full name
- **Parameters**:
  - `first_name` (str): First name
  - `last_name` (str): Last name
  - `middle_name` (str, optional): Middle name
- **Returns**: str - Formatted full name
- **Example**:
```python
def get_formatted_name(first_name, last_name, middle_name=''):
    """Return a full name, neatly formatted."""
    if middle_name:
        full_name = f"{first_name} {middle_name} {last_name}"
    else:
        full_name = f"{first_name} {last_name}"
    return full_name.title()

name = get_formatted_name("john", "doe")  # Returns: "John Doe"
full_name = get_formatted_name("jane", "smith", "marie")  # Returns: "Jane Marie Smith"
```

#### `compute(a, b)`
- **Description**: Performs computation on two numbers
- **Parameters**:
  - `a`: First number
  - `b`: Second number
- **Returns**: Result of computation
- **Example**:
```python
def compute(a, b):
    """Compute sum of two numbers."""
    return a + b

result = compute(5, 3)  # Returns: 8
```

### Function Parameters

#### Positional Parameters
```python
def demo(a, b, c):
    print(f"a={a}, b={b}, c={c}")

demo(1, 2, 3)  # a=1, b=2, c=3
```

#### Keyword Parameters
```python
def describe_pet(animal_type, pet_name):
    print(f"I have a {animal_type} named {pet_name}")

describe_pet(pet_name="Buddy", animal_type="dog")
```

#### Default Parameters
```python
def describe_pet(pet_name, animal_type="dog"):
    print(f"I have a {animal_type} named {pet_name}")

describe_pet("Buddy")  # Uses default animal_type="dog"
```

## Object-Oriented Programming

### Class Definition Syntax

```python
class ClassName:
    """Class docstring"""
    
    # Class attribute
    class_attribute = "value"
    
    def __init__(self, parameters):
        """Constructor method"""
        self.instance_attribute = parameters
    
    def method_name(self):
        """Instance method"""
        return self.instance_attribute
```

### Classes from the Project

#### `Dog` Class

##### Class Definition
```python
class Dog:
    """A simple attempt to model a dog."""
    
    # Class object attribute
    species = "mammal"
    
    def __init__(self, name, age):
        """Initialize name and age attributes."""
        self.name = name
        self.age = age
    
    def sit(self):
        """Simulate a dog sitting in response to a command."""
        print(f"{self.name} is now sitting.")
    
    def roll_over(self):
        """Simulate rolling over in response to a command."""
        print(f"{self.name} rolled over!")
```

##### Attributes
- **`species`** (class attribute): Always "mammal" for all dogs
- **`name`** (instance attribute): The dog's name
- **`age`** (instance attribute): The dog's age

##### Methods

###### `__init__(self, name, age)`
- **Description**: Constructor to initialize a new Dog instance
- **Parameters**:
  - `name` (str): The dog's name
  - `age` (int): The dog's age
- **Example**:
```python
my_dog = Dog("Buddy", 3)
```

###### `sit(self)`
- **Description**: Makes the dog sit
- **Parameters**: None
- **Returns**: None (prints action)
- **Example**:
```python
my_dog = Dog("Buddy", 3)
my_dog.sit()  # Output: Buddy is now sitting.
```

###### `roll_over(self)`
- **Description**: Makes the dog roll over
- **Parameters**: None
- **Returns**: None (prints action)
- **Example**:
```python
my_dog = Dog("Buddy", 3)
my_dog.roll_over()  # Output: Buddy rolled over!
```

#### `Circle` Class

##### Class Definition
```python
class Circle:
    """A circle class with radius and methods."""
    
    pi = 3.14159  # Class object attribute
    
    def __init__(self, radius=1):
        """Initialize circle with radius."""
        self.radius = radius
    
    def setRadius(self, new_radius):
        """Set a new radius."""
        self.radius = new_radius
    
    def getCircumference(self):
        """Calculate and return circumference."""
        return self.radius * self.pi * 2
```

##### Attributes
- **`pi`** (class attribute): Mathematical constant π
- **`radius`** (instance attribute): Circle's radius

##### Methods

###### `__init__(self, radius=1)`
- **Description**: Initialize circle with radius (default 1)
- **Parameters**:
  - `radius` (int/float, optional): Circle radius
- **Example**:
```python
circle1 = Circle()     # radius = 1
circle2 = Circle(5)    # radius = 5
```

###### `setRadius(self, new_radius)`
- **Description**: Updates the circle's radius
- **Parameters**:
  - `new_radius` (int/float): New radius value
- **Example**:
```python
circle = Circle(3)
circle.setRadius(7)
```

###### `getCircumference(self)`
- **Description**: Calculates circle circumference
- **Returns**: float - Circumference value
- **Example**:
```python
circle = Circle(5)
circumference = circle.getCircumference()  # Returns: 31.4159
```

#### `Animal` Class (Abstract Base Class)

```python
class Animal:
    """Abstract base class for animals."""
    
    def __init__(self, name):
        """Initialize animal with name."""
        self.name = name
    
    def speak(self):
        """Abstract method - must be implemented by subclasses."""
        raise NotImplementedError("Subclass must implement abstract method")
```

##### Inheritance Example

```python
class Dog(Animal):
    """Dog class inheriting from Animal."""
    
    def speak(self):
        """Dog's implementation of speak method."""
        return f"{self.name} says Woof!"

class Cat(Animal):
    """Cat class inheriting from Animal."""
    
    def speak(self):
        """Cat's implementation of speak method."""
        return f"{self.name} says Meow!"
```

#### `Book` Class (with Special Methods)

```python
class Book:
    """A book class demonstrating special methods."""
    
    def __init__(self, title, author, pages):
        """Initialize book attributes."""
        self.title = title
        self.author = author
        self.pages = pages
    
    def __str__(self):
        """String representation of the book."""
        return f"{self.title} by {self.author}"
    
    def __len__(self):
        """Return number of pages."""
        return self.pages
    
    def __del__(self):
        """Destructor method."""
        print(f"Book '{self.title}' has been deleted")
```

##### Special Methods

###### `__str__(self)`
- **Description**: Returns string representation of the book
- **Returns**: str - Human-readable string
- **Example**:
```python
book = Book("Python Guide", "John Doe", 200)
print(str(book))  # Output: Python Guide by John Doe
```

###### `__len__(self)`
- **Description**: Returns the number of pages
- **Returns**: int - Number of pages
- **Example**:
```python
book = Book("Python Guide", "John Doe", 200)
print(len(book))  # Output: 200
```

###### `__del__(self)`
- **Description**: Destructor called when object is deleted
- **Example**:
```python
book = Book("Python Guide", "John Doe", 200)
del book  # Output: Book 'Python Guide' has been deleted
```

### Inheritance

#### Single Inheritance
```python
class Animal:
    def speak(self):
        pass

class Dog(Animal):  # Dog inherits from Animal
    def speak(self):
        return "Woof!"
```

#### Method Overriding
- Subclasses can override parent class methods
- Use `super()` to call parent methods

```python
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # Call parent constructor
        self.breed = breed
```

### Polymorphism

#### Example Function Using Polymorphism
```python
def pet_speak(pet):
    """Function that works with any pet that has a speak method."""
    return pet.speak()

# Usage
dog = Dog("Buddy")
cat = Cat("Whiskers")

print(pet_speak(dog))  # Output: Buddy says Woof!
print(pet_speak(cat))  # Output: Whiskers says Meow!
```

## Control Flow

### Conditional Statements

#### `if` Statement
```python
if condition:
    # code block
    pass
```

#### `if-elif-else` Statement
```python
if condition1:
    # code block 1
elif condition2:
    # code block 2
else:
    # default code block
```

### Loops

#### `while` Loop
```python
while condition:
    # code block
    # make sure to modify condition to avoid infinite loop
```

#### `for` Loop
```python
for item in iterable:
    # code block
```

## Examples and Usage

### Basic Data Type Operations

#### Working with Lists
```python
# Creating and modifying lists
fruits = ['apple', 'banana', 'cherry']
fruits.append('date')
fruits.insert(1, 'blueberry')
print(fruits)  # ['apple', 'blueberry', 'banana', 'cherry', 'date']

# List comprehension
squares = [x**2 for x in range(5)]
print(squares)  # [0, 1, 4, 9, 16]
```

#### Working with Dictionaries
```python
# Creating and accessing dictionaries
person = {
    'name': 'Alice',
    'age': 30,
    'city': 'New York'
}

print(person['name'])  # Alice
print(person.get('country', 'Unknown'))  # Unknown

# Adding new key-value pairs
person['email'] = 'alice@example.com'
```

#### Working with Sets
```python
# Set operations
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

union = set1.union(set2)          # {1, 2, 3, 4, 5, 6}
intersection = set1.intersection(set2)  # {3, 4}
difference = set1.difference(set2)      # {1, 2}
```

### Function Examples

#### Function with Multiple Return Values
```python
def calculate_stats(numbers):
    """Calculate min, max, and average of a list of numbers."""
    if not numbers:
        return None, None, None
    
    min_val = min(numbers)
    max_val = max(numbers)
    avg_val = sum(numbers) / len(numbers)
    
    return min_val, max_val, avg_val

# Usage
data = [1, 2, 3, 4, 5]
minimum, maximum, average = calculate_stats(data)
print(f"Min: {minimum}, Max: {maximum}, Avg: {average}")
```

#### Function with Variable Arguments
```python
def print_args(*args, **kwargs):
    """Print all positional and keyword arguments."""
    print("Positional arguments:", args)
    print("Keyword arguments:", kwargs)

# Usage
print_args(1, 2, 3, name="Alice", age=30)
# Output:
# Positional arguments: (1, 2, 3)
# Keyword arguments: {'name': 'Alice', 'age': 30}
```

### Object-Oriented Examples

#### Creating and Using Objects
```python
# Create instances
dog1 = Dog("Buddy", 3)
dog2 = Dog("Max", 5)

# Access attributes
print(f"{dog1.name} is {dog1.age} years old")

# Call methods
dog1.sit()
dog2.roll_over()

# Access class attributes
print(f"All dogs are {Dog.species}")
```

#### Inheritance Example
```python
class ElectricCar(Car):  # Assuming Car class exists
    """Electric car class inheriting from Car."""
    
    def __init__(self, make, model, year, battery_size):
        """Initialize electric car attributes."""
        super().__init__(make, model, year)
        self.battery_size = battery_size
    
    def describe_battery(self):
        """Print battery information."""
        print(f"This car has a {self.battery_size}-kWh battery.")

# Usage
my_tesla = ElectricCar("Tesla", "Model S", 2023, 100)
my_tesla.describe_battery()
```

## Advanced Topics

### Error Handling

#### Basic Exception Handling
```python
try:
    # code that might raise an exception
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero!")
except Exception as e:
    print(f"An error occurred: {e}")
finally:
    print("This always executes")
```

### File Operations

#### Reading Files
```python
try:
    with open('filename.txt', 'r') as file:
        content = file.read()
        print(content)
except FileNotFoundError:
    print("File not found!")
```

#### Writing Files
```python
with open('output.txt', 'w') as file:
    file.write("Hello, World!")
```

### List Comprehensions

#### Basic List Comprehension
```python
# Traditional approach
squares = []
for x in range(10):
    squares.append(x**2)

# List comprehension
squares = [x**2 for x in range(10)]
```

#### Conditional List Comprehension
```python
# Even numbers only
evens = [x for x in range(20) if x % 2 == 0]

# Complex transformations
names = ['alice', 'bob', 'charlie']
capitalized = [name.capitalize() for name in names if len(name) > 3]
```

### Dictionary Comprehensions

```python
# Square mapping
squares_dict = {x: x**2 for x in range(5)}
# Result: {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# Filtering
filtered_dict = {k: v for k, v in original_dict.items() if v > 10}
```

### Lambda Functions

```python
# Basic lambda
square = lambda x: x**2
print(square(5))  # 25

# Lambda with higher-order functions
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x**2, numbers))
evens = list(filter(lambda x: x % 2 == 0, numbers))
```

## Best Practices

### Code Style
1. Use descriptive variable and function names
2. Follow PEP 8 style guidelines
3. Write docstrings for functions and classes
4. Use type hints when appropriate

### Function Design
1. Keep functions small and focused
2. Use default parameters when appropriate
3. Return meaningful values
4. Handle edge cases

### Class Design
1. Use proper naming conventions (PascalCase for classes)
2. Implement `__str__` and `__repr__` methods
3. Use inheritance appropriately
4. Follow the principle of least surprise

### Error Handling
1. Use specific exception types
2. Don't suppress exceptions without good reason
3. Provide helpful error messages
4. Use `finally` blocks for cleanup

## Conclusion

This documentation covers all the major components, functions, and classes found in the Python learning project. Each section provides comprehensive information about usage, parameters, return values, and practical examples. The project serves as an excellent foundation for learning Python programming concepts from basic data types to advanced object-oriented programming.

For additional help with any specific function or method, use Python's built-in `help()` function or check the docstrings provided in the code.