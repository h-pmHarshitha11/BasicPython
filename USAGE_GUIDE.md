# Python Learning Project - Usage Guide

## Quick Start Guide

This guide provides step-by-step instructions for using each component of the Python learning project. Follow the examples below to get hands-on experience with Python programming concepts.

## Notebook-by-Notebook Usage Guide

### 1. Getting Started (01_Basics.ipynb)

#### Understanding Python Keywords
```python
# Check all Python keywords
import keyword
print(keyword.kwlist)
print(f"Total keywords: {len(keyword.kwlist)}")

# Example of using keywords
if True:
    print("This uses the 'if' and 'True' keywords")
```

#### Working with Identifiers
```python
# Valid identifier examples
username = "alice"
user_age = 25
_private_var = "hidden"
camelCaseVar = "example"

# Invalid identifiers (these will cause errors)
# 2username = "invalid"  # Can't start with number
# user-name = "invalid"  # Can't use hyphens
# class = "invalid"      # Can't use keywords
```

#### Basic Print Operations
```python
# Simple printing
print("Python is cool!!")

# Multiple values
print("Name:", username, "Age:", user_age)

# Using f-strings (formatted strings)
print(f"Hello, {username}! You are {user_age} years old.")
```

### 2. Working with Numbers (02_Numbers.ipynb)

#### Integer Operations
```python
# Basic arithmetic
a = 10
b = 3

print(f"Addition: {a} + {b} = {a + b}")
print(f"Subtraction: {a} - {b} = {a - b}")
print(f"Multiplication: {a} * {b} = {a * b}")
print(f"Division: {a} / {b} = {a / b}")
print(f"Floor Division: {a} // {b} = {a // b}")
print(f"Modulus: {a} % {b} = {a % b}")
print(f"Exponentiation: {a} ** {b} = {a ** b}")
```

#### Float Operations
```python
# Working with decimals
price = 29.99
tax_rate = 0.08
total = price * (1 + tax_rate)

print(f"Price: ${price}")
print(f"Tax rate: {tax_rate:.1%}")
print(f"Total: ${total:.2f}")
```

#### Type Conversion
```python
# Converting between types
string_number = "42"
integer_value = int(string_number)
float_value = float(string_number)

print(f"String: {string_number} (type: {type(string_number)})")
print(f"Integer: {integer_value} (type: {type(integer_value)})")
print(f"Float: {float_value} (type: {type(float_value)})")
```

### 3. Taking User Input (02_Taking Input.ipynb)

#### Basic Input
```python
# Getting user input
name = input("Enter your name: ")
age = input("Enter your age: ")

print(f"Hello {name}, you are {age} years old!")
print(f"Input type: {type(name)}")  # Always string
```

#### Converting Input Types
```python
# Converting string input to numbers
age_str = input("Enter your age: ")
age_num = int(age_str)

birth_year = 2023 - age_num
print(f"You were born around {birth_year}")

# Handling decimal input
height_str = input("Enter your height in meters: ")
height_float = float(height_str)
print(f"Your height is {height_float} meters")
```

#### Input Validation Example
```python
# Simple validation
while True:
    try:
        age = int(input("Enter your age (number only): "))
        if age > 0:
            print(f"Valid age: {age}")
            break
        else:
            print("Age must be positive!")
    except ValueError:
        print("Please enter a valid number!")
```

### 4. String Manipulation (03 - Strings.ipynb)

#### Basic String Operations
```python
# Creating strings
message = "Hello, Python!"
name = 'Alice'
multiline = """This is a
multi-line string"""

print(f"Message: {message}")
print(f"Name: {name}")
print(f"Multiline: {multiline}")
```

#### String Methods in Action
```python
text = "  Python Programming  "

# Common string methods
print(f"Original: '{text}'")
print(f"Lowercase: '{text.lower()}'")
print(f"Uppercase: '{text.upper()}'")
print(f"Stripped: '{text.strip()}'")
print(f"Title case: '{text.strip().title()}'")
print(f"Replace: '{text.replace('Python', 'Java')}'")
```

#### String Indexing and Slicing
```python
language = "Python"

# Indexing
print(f"First character: {language[0]}")
print(f"Last character: {language[-1]}")

# Slicing
print(f"First 3 characters: {language[:3]}")
print(f"Last 3 characters: {language[-3:]}")
print(f"Middle characters: {language[1:5]}")
print(f"Every second character: {language[::2]}")
```

#### Practical String Example
```python
# Email validation (simple example)
email = input("Enter your email: ")

if "@" in email and "." in email:
    username = email.split("@")[0]
    domain = email.split("@")[1]
    print(f"Username: {username}")
    print(f"Domain: {domain}")
else:
    print("Invalid email format")
```

### 5. List Operations (04 - Lists.ipynb)

#### Creating and Modifying Lists
```python
# Different ways to create lists
fruits = ['apple', 'banana', 'cherry']
numbers = [1, 2, 3, 4, 5]
mixed = [1, 'hello', 3.14, True]
empty_list = []

print(f"Fruits: {fruits}")
print(f"Numbers: {numbers}")
print(f"Mixed: {mixed}")
```

#### List Methods in Practice
```python
shopping_list = ['milk', 'bread', 'eggs']

# Adding items
shopping_list.append('butter')
shopping_list.insert(1, 'cheese')
print(f"After adding: {shopping_list}")

# Removing items
shopping_list.remove('bread')
removed_item = shopping_list.pop()
print(f"After removing: {shopping_list}")
print(f"Removed item: {removed_item}")

# Finding items
if 'milk' in shopping_list:
    print("Don't forget the milk!")

print(f"Eggs appear {shopping_list.count('eggs')} times")
```

#### List Comprehensions
```python
# Creating lists with comprehensions
squares = [x**2 for x in range(10)]
evens = [x for x in range(20) if x % 2 == 0]
names = ['alice', 'bob', 'charlie']
capitalized_names = [name.capitalize() for name in names]

print(f"Squares: {squares}")
print(f"Evens: {evens}")
print(f"Capitalized: {capitalized_names}")
```

#### Practical List Example
```python
# Grade calculator
grades = []

while True:
    grade_input = input("Enter a grade (or 'done' to finish): ")
    if grade_input.lower() == 'done':
        break
    try:
        grade = float(grade_input)
        grades.append(grade)
    except ValueError:
        print("Invalid grade. Please enter a number.")

if grades:
    average = sum(grades) / len(grades)
    print(f"Grades: {grades}")
    print(f"Average: {average:.2f}")
    print(f"Highest: {max(grades)}")
    print(f"Lowest: {min(grades)}")
```

### 6. Dictionary Operations (05 - Dictionaries.ipynb)

#### Creating and Using Dictionaries
```python
# Creating dictionaries
person = {
    'name': 'Alice',
    'age': 30,
    'city': 'New York',
    'occupation': 'Engineer'
}

# Accessing values
print(f"Name: {person['name']}")
print(f"Age: {person.get('age')}")
print(f"Country: {person.get('country', 'Unknown')}")
```

#### Dictionary Methods
```python
# Working with keys and values
print(f"Keys: {list(person.keys())}")
print(f"Values: {list(person.values())}")
print(f"Items: {list(person.items())}")

# Adding and updating
person['email'] = 'alice@example.com'
person.update({'phone': '555-1234', 'age': 31})
print(f"Updated person: {person}")
```

#### Practical Dictionary Example
```python
# Word frequency counter
text = "python is great python is powerful python is fun"
words = text.split()

word_count = {}
for word in words:
    if word in word_count:
        word_count[word] += 1
    else:
        word_count[word] = 1

# Or using get method
word_count_v2 = {}
for word in words:
    word_count_v2[word] = word_count_v2.get(word, 0) + 1

print(f"Word frequencies: {word_count}")
```

### 7. Tuple Operations (06 - Tuples.ipynb)

#### Working with Tuples
```python
# Creating tuples
coordinates = (10, 20)
rgb_color = (255, 128, 0)
single_item = (42,)  # Note the comma
empty_tuple = ()

print(f"Coordinates: {coordinates}")
print(f"RGB Color: {rgb_color}")
print(f"Single item: {single_item}")
```

#### Tuple Unpacking
```python
# Unpacking tuples
point = (3, 4)
x, y = point
print(f"X: {x}, Y: {y}")

# Multiple assignment
name, age, city = ('Alice', 30, 'New York')
print(f"{name} is {age} years old and lives in {city}")

# Swapping variables
a, b = 10, 20
a, b = b, a
print(f"After swapping: a={a}, b={b}")
```

#### Practical Tuple Example
```python
# Function returning multiple values
def get_name_parts(full_name):
    parts = full_name.split()
    if len(parts) >= 2:
        return parts[0], parts[-1], ' '.join(parts[1:-1])
    else:
        return parts[0], '', ''

first, last, middle = get_name_parts("John Michael Doe")
print(f"First: {first}, Middle: {middle}, Last: {last}")
```

### 8. Set Operations (07 - Sets.ipynb)

#### Creating and Using Sets
```python
# Creating sets
fruits = {'apple', 'banana', 'cherry'}
numbers = {1, 2, 3, 4, 5}
from_list = set([1, 2, 2, 3, 3, 4])  # Duplicates removed

print(f"Fruits: {fruits}")
print(f"Numbers: {numbers}")
print(f"From list: {from_list}")
```

#### Set Operations
```python
set1 = {1, 2, 3, 4}
set2 = {3, 4, 5, 6}

# Set operations
union = set1.union(set2)
intersection = set1.intersection(set2)
difference = set1.difference(set2)
symmetric_difference = set1.symmetric_difference(set2)

print(f"Set 1: {set1}")
print(f"Set 2: {set2}")
print(f"Union: {union}")
print(f"Intersection: {intersection}")
print(f"Difference (1-2): {difference}")
print(f"Symmetric difference: {symmetric_difference}")
```

#### Practical Set Example
```python
# Remove duplicates and find common elements
students_math = {'Alice', 'Bob', 'Charlie', 'David'}
students_science = {'Bob', 'Charlie', 'Eve', 'Frank'}

# Students in both classes
both_classes = students_math.intersection(students_science)
print(f"Students in both classes: {both_classes}")

# All students
all_students = students_math.union(students_science)
print(f"All students: {all_students}")

# Only in math
only_math = students_math.difference(students_science)
print(f"Only in math: {only_math}")
```

### 9. Functions (Functions.ipynb)

#### Basic Function Creation
```python
# Simple function
def greet():
    """Display a greeting message."""
    print("Hello, World!")

greet()
```

#### Functions with Parameters
```python
# Function with parameters
def greet_person(name, age=None):
    """Greet a person with optional age."""
    greeting = f"Hello, {name}!"
    if age:
        greeting += f" You are {age} years old."
    print(greeting)

# Different ways to call
greet_person("Alice")
greet_person("Bob", 25)
greet_person(age=30, name="Charlie")  # Keyword arguments
```

#### Functions with Return Values
```python
# Function that returns values
def calculate_circle_area(radius):
    """Calculate the area of a circle."""
    import math
    return math.pi * radius ** 2

def get_full_name(first, last, middle=''):
    """Create full name from parts."""
    if middle:
        return f"{first} {middle} {last}"
    return f"{first} {last}"

# Using functions
area = calculate_circle_area(5)
print(f"Circle area: {area:.2f}")

full_name = get_full_name("John", "Doe", "Michael")
print(f"Full name: {full_name}")
```

#### Practical Function Examples
```python
# Temperature converter
def celsius_to_fahrenheit(celsius):
    """Convert Celsius to Fahrenheit."""
    return (celsius * 9/5) + 32

def fahrenheit_to_celsius(fahrenheit):
    """Convert Fahrenheit to Celsius."""
    return (fahrenheit - 32) * 5/9

# Password validator
def is_valid_password(password):
    """Check if password meets requirements."""
    if len(password) < 8:
        return False, "Password must be at least 8 characters"
    
    has_upper = any(c.isupper() for c in password)
    has_lower = any(c.islower() for c in password)
    has_digit = any(c.isdigit() for c in password)
    
    if not (has_upper and has_lower and has_digit):
        return False, "Password must contain uppercase, lowercase, and digits"
    
    return True, "Password is valid"

# Usage
temp_c = 25
temp_f = celsius_to_fahrenheit(temp_c)
print(f"{temp_c}°C = {temp_f}°F")

valid, message = is_valid_password("MyPass123")
print(f"Password validation: {message}")
```

### 10. Object-Oriented Programming (ObjectOrientedProgramming.ipynb)

#### Creating and Using Classes
```python
# Basic class definition
class Dog:
    """A simple dog class."""
    
    # Class attribute
    species = "Canis lupus"
    
    def __init__(self, name, age, breed):
        """Initialize dog attributes."""
        self.name = name
        self.age = age
        self.breed = breed
    
    def bark(self):
        """Make the dog bark."""
        return f"{self.name} says Woof!"
    
    def get_info(self):
        """Return dog information."""
        return f"{self.name} is a {self.age}-year-old {self.breed}"

# Creating and using objects
my_dog = Dog("Buddy", 3, "Golden Retriever")
your_dog = Dog("Max", 5, "German Shepherd")

print(my_dog.bark())
print(my_dog.get_info())
print(f"Species: {Dog.species}")
```

#### Inheritance Example
```python
# Base class
class Animal:
    """Base animal class."""
    
    def __init__(self, name, age):
        self.name = name
        self.age = age
    
    def make_sound(self):
        """Override in subclasses."""
        pass
    
    def get_info(self):
        return f"{self.name} is {self.age} years old"

# Derived classes
class Dog(Animal):
    """Dog class inheriting from Animal."""
    
    def __init__(self, name, age, breed):
        super().__init__(name, age)
        self.breed = breed
    
    def make_sound(self):
        return f"{self.name} barks: Woof!"

class Cat(Animal):
    """Cat class inheriting from Animal."""
    
    def make_sound(self):
        return f"{self.name} meows: Meow!"

# Using inheritance
animals = [
    Dog("Buddy", 3, "Labrador"),
    Cat("Whiskers", 2),
    Dog("Rex", 5, "Bulldog")
]

for animal in animals:
    print(animal.get_info())
    print(animal.make_sound())
    print("---")
```

#### Practical OOP Example
```python
# Bank account class
class BankAccount:
    """A simple bank account class."""
    
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance
        self.transactions = []
    
    def deposit(self, amount):
        """Deposit money to account."""
        if amount > 0:
            self.balance += amount
            self.transactions.append(f"Deposited ${amount}")
            return True
        return False
    
    def withdraw(self, amount):
        """Withdraw money from account."""
        if 0 < amount <= self.balance:
            self.balance -= amount
            self.transactions.append(f"Withdrew ${amount}")
            return True
        return False
    
    def get_balance(self):
        """Get current balance."""
        return self.balance
    
    def get_statement(self):
        """Get account statement."""
        statement = f"Account holder: {self.owner}\n"
        statement += f"Current balance: ${self.balance}\n"
        statement += "Recent transactions:\n"
        for transaction in self.transactions[-5:]:  # Last 5 transactions
            statement += f"  - {transaction}\n"
        return statement

# Usage
account = BankAccount("Alice Johnson", 1000)
account.deposit(500)
account.withdraw(200)
account.deposit(100)

print(account.get_statement())
```

## Common Use Cases and Patterns

### 1. Data Processing Pipeline
```python
def process_data(raw_data):
    """Process raw data through multiple steps."""
    # Step 1: Clean data
    cleaned = [item.strip().lower() for item in raw_data if item.strip()]
    
    # Step 2: Filter data
    filtered = [item for item in cleaned if len(item) > 3]
    
    # Step 3: Transform data
    transformed = [item.title() for item in filtered]
    
    return transformed

# Usage
raw_data = [" Apple ", "Hi", " Banana ", "", "Cherry ", "No"]
processed = process_data(raw_data)
print(f"Processed data: {processed}")
```

### 2. Configuration Management
```python
class Config:
    """Application configuration."""
    
    def __init__(self):
        self.settings = {
            'debug': False,
            'max_users': 100,
            'timeout': 30
        }
    
    def get(self, key, default=None):
        return self.settings.get(key, default)
    
    def set(self, key, value):
        self.settings[key] = value
    
    def load_from_dict(self, config_dict):
        self.settings.update(config_dict)

# Usage
config = Config()
config.set('debug', True)
print(f"Debug mode: {config.get('debug')}")
```

### 3. Error Handling Patterns
```python
def safe_divide(a, b):
    """Safely divide two numbers."""
    try:
        result = a / b
        return result, None
    except ZeroDivisionError:
        return None, "Cannot divide by zero"
    except TypeError:
        return None, "Invalid input types"

def process_file(filename):
    """Process a file with error handling."""
    try:
        with open(filename, 'r') as file:
            content = file.read()
            return content.strip().split('\n')
    except FileNotFoundError:
        print(f"File {filename} not found")
        return []
    except PermissionError:
        print(f"No permission to read {filename}")
        return []

# Usage
result, error = safe_divide(10, 2)
if error:
    print(f"Error: {error}")
else:
    print(f"Result: {result}")
```

## Best Practices Summary

### 1. Code Organization
- Keep functions small and focused
- Use meaningful names for variables and functions
- Group related functionality into classes
- Use modules to organize large projects

### 2. Error Handling
- Always handle potential errors
- Use specific exception types
- Provide helpful error messages
- Don't suppress exceptions unnecessarily

### 3. Documentation
- Write docstrings for all functions and classes
- Use comments for complex logic
- Keep documentation up to date
- Include usage examples

### 4. Testing Your Code
```python
def test_functions():
    """Simple test examples."""
    
    # Test data processing
    assert process_data(["  Apple  ", "Hi"]) == ["Apple"]
    
    # Test calculations
    assert celsius_to_fahrenheit(0) == 32
    assert celsius_to_fahrenheit(100) == 212
    
    print("All tests passed!")

# Run tests
test_functions()
```

This usage guide provides practical, hands-on examples for every component of the Python learning project. Each section builds upon previous concepts and demonstrates real-world applications of the programming concepts taught in the notebooks.