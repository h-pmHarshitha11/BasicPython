# Python Learning Project - Quick Reference Guide

## Table of Contents

1. [Built-in Functions](#built-in-functions)
2. [String Methods](#string-methods)
3. [List Methods](#list-methods)
4. [Dictionary Methods](#dictionary-methods)
5. [Set Methods](#set-methods)
6. [Custom Functions](#custom-functions)
7. [Classes and Methods](#classes-and-methods)
8. [Control Flow](#control-flow)
9. [Operators](#operators)
10. [Common Patterns](#common-patterns)

## Built-in Functions

### Basic I/O Functions
```python
print(*objects, sep=' ', end='\n')     # Print objects to console
input(prompt='')                       # Get user input as string
help(object)                          # Display help for object
```

### Type and Conversion Functions
```python
type(object)                          # Return object's type
len(sequence)                         # Return length of sequence
str(object)                           # Convert to string
int(object, base=10)                  # Convert to integer
float(object)                         # Convert to float
bool(object)                          # Convert to boolean
list(iterable)                        # Convert to list
tuple(iterable)                       # Convert to tuple
set(iterable)                         # Convert to set
dict(**kwargs)                        # Create dictionary
```

### Math Functions
```python
abs(number)                           # Absolute value
min(iterable)                         # Minimum value
max(iterable)                         # Maximum value
sum(iterable, start=0)                # Sum of values
round(number, ndigits=None)           # Round number
pow(base, exp, mod=None)              # Power function
```

### Iteration Functions
```python
range(start, stop, step=1)            # Generate number sequence
enumerate(iterable, start=0)          # Add counter to iterable
zip(*iterables)                       # Combine iterables
sorted(iterable, key=None, reverse=False)  # Return sorted list
reversed(sequence)                    # Return reversed iterator
```

### Conditional Functions
```python
all(iterable)                         # True if all elements are true
any(iterable)                         # True if any element is true
```

## String Methods

### Case Conversion
```python
str.lower()                           # Convert to lowercase
str.upper()                           # Convert to uppercase
str.title()                           # Title Case
str.capitalize()                      # Capitalize first letter
str.swapcase()                        # Swap case
```

### Whitespace and Formatting
```python
str.strip(chars=None)                 # Remove leading/trailing whitespace
str.lstrip(chars=None)                # Remove leading whitespace
str.rstrip(chars=None)                # Remove trailing whitespace
str.center(width, fillchar=' ')       # Center string
str.ljust(width, fillchar=' ')        # Left justify
str.rjust(width, fillchar=' ')        # Right justify
str.zfill(width)                      # Pad with zeros
```

### Search and Replace
```python
str.find(sub, start=0, end=len)       # Find substring (returns index or -1)
str.index(sub, start=0, end=len)      # Find substring (raises ValueError)
str.count(sub, start=0, end=len)      # Count occurrences
str.replace(old, new, count=-1)       # Replace substring
str.startswith(prefix, start=0, end=len)  # Check if starts with prefix
str.endswith(suffix, start=0, end=len)    # Check if ends with suffix
```

### Split and Join
```python
str.split(sep=None, maxsplit=-1)      # Split string into list
str.rsplit(sep=None, maxsplit=-1)     # Split from right
str.partition(sep)                    # Split into 3 parts
str.join(iterable)                    # Join strings with separator
```

### Character Tests
```python
str.isalpha()                         # True if all alphabetic
str.isdigit()                         # True if all digits
str.isalnum()                         # True if alphanumeric
str.isspace()                         # True if all whitespace
str.islower()                         # True if all lowercase
str.isupper()                         # True if all uppercase
str.istitle()                         # True if title case
```

## List Methods

### Adding Elements
```python
list.append(item)                     # Add item to end
list.insert(index, item)              # Insert item at index
list.extend(iterable)                 # Add all items from iterable
```

### Removing Elements
```python
list.remove(item)                     # Remove first occurrence
list.pop(index=-1)                    # Remove and return item at index
list.clear()                          # Remove all items
del list[index]                       # Delete item at index
del list[start:end]                   # Delete slice
```

### Finding and Counting
```python
list.index(item, start=0, end=len)    # Find index of item
list.count(item)                      # Count occurrences
```

### Sorting and Reversing
```python
list.sort(key=None, reverse=False)    # Sort list in place
list.reverse()                        # Reverse list in place
```

### Copying
```python
list.copy()                           # Shallow copy
list[:]                               # Shallow copy (slice)
```

## Dictionary Methods

### Accessing Values
```python
dict.get(key, default=None)           # Get value with default
dict.setdefault(key, default=None)    # Get or set default value
dict[key]                             # Direct access (raises KeyError)
```

### Adding/Updating
```python
dict.update(other)                    # Update with another dict
dict[key] = value                     # Set value
```

### Removing
```python
dict.pop(key, default=None)           # Remove and return value
dict.popitem()                        # Remove and return (key, value)
dict.clear()                          # Remove all items
del dict[key]                         # Delete key
```

### Views
```python
dict.keys()                           # View of keys
dict.values()                         # View of values
dict.items()                          # View of (key, value) pairs
```

### Copying
```python
dict.copy()                           # Shallow copy
```

## Set Methods

### Adding Elements
```python
set.add(item)                         # Add single item
set.update(iterable)                  # Add multiple items
```

### Removing Elements
```python
set.remove(item)                      # Remove item (raises KeyError)
set.discard(item)                     # Remove item (no error)
set.pop()                             # Remove and return arbitrary item
set.clear()                           # Remove all items
```

### Set Operations
```python
set.union(other)                      # Union (|)
set.intersection(other)               # Intersection (&)
set.difference(other)                 # Difference (-)
set.symmetric_difference(other)       # Symmetric difference (^)
set.issubset(other)                   # Check if subset (<=)
set.issuperset(other)                 # Check if superset (>=)
set.isdisjoint(other)                 # Check if no common elements
```

### Copying
```python
set.copy()                            # Shallow copy
```

## Custom Functions

### Function Definition
```python
def function_name(param1, param2=default, *args, **kwargs):
    """Docstring describing the function."""
    # Function body
    return value
```

### Examples from Project
```python
greet_user()                          # Simple greeting
greet_user(username)                  # Personalized greeting
describe_pet(animal_type, pet_name)   # Pet description
get_formatted_name(first, last, middle='')  # Format full name
compute(a, b)                         # Basic computation
```

## Classes and Methods

### Class Definition
```python
class ClassName:
    """Class docstring."""
    
    class_attribute = "value"
    
    def __init__(self, parameters):
        """Constructor."""
        self.instance_attribute = parameters
    
    def method_name(self):
        """Instance method."""
        return self.instance_attribute
```

### Dog Class
```python
class Dog:
    species = "mammal"                # Class attribute
    
    def __init__(self, name, age):    # Constructor
        self.name = name              # Instance attributes
        self.age = age
    
    def sit(self):                    # Instance method
        # Makes dog sit
    
    def roll_over(self):              # Instance method
        # Makes dog roll over
```

### Circle Class
```python
class Circle:
    pi = 3.14159                      # Class attribute
    
    def __init__(self, radius=1):     # Constructor with default
        self.radius = radius
    
    def setRadius(self, new_radius):  # Setter method
        # Updates radius
    
    def getCircumference(self):       # Getter method
        # Returns circumference
```

### Book Class (Special Methods)
```python
class Book:
    def __init__(self, title, author, pages):
        # Initialize attributes
    
    def __str__(self):                # String representation
        # Returns readable string
    
    def __len__(self):                # Length function
        # Returns number of pages
    
    def __del__(self):                # Destructor
        # Cleanup when deleted
```

## Control Flow

### Conditional Statements
```python
if condition:
    # code block
elif condition:
    # code block
else:
    # code block
```

### Loops
```python
# For loop
for item in iterable:
    # code block
    break       # Exit loop
    continue    # Skip to next iteration

# While loop
while condition:
    # code block
    break       # Exit loop
    continue    # Skip to next iteration
```

### Exception Handling
```python
try:
    # risky code
except SpecificError:
    # handle specific error
except Exception as e:
    # handle any error
else:
    # runs if no exception
finally:
    # always runs
```

## Operators

### Arithmetic Operators
```python
+     # Addition
-     # Subtraction
*     # Multiplication
/     # Division
//    # Floor division
%     # Modulus
**    # Exponentiation
```

### Comparison Operators
```python
==    # Equal to
!=    # Not equal to
<     # Less than
>     # Greater than
<=    # Less than or equal to
>=    # Greater than or equal to
```

### Logical Operators
```python
and   # Logical AND
or    # Logical OR
not   # Logical NOT
```

### Membership Operators
```python
in        # Item in sequence
not in    # Item not in sequence
```

### Identity Operators
```python
is        # Same object
is not    # Different object
```

### Assignment Operators
```python
=     # Assign
+=    # Add and assign
-=    # Subtract and assign
*=    # Multiply and assign
/=    # Divide and assign
//=   # Floor divide and assign
%=    # Modulus and assign
**=   # Exponent and assign
```

## Common Patterns

### List Comprehensions
```python
[expression for item in iterable]                    # Basic
[expression for item in iterable if condition]       # With filter
[expression if condition else other for item in iterable]  # Conditional expression
```

### Dictionary Comprehensions
```python
{key: value for item in iterable}                    # Basic
{key: value for item in iterable if condition}       # With filter
```

### Set Comprehensions
```python
{expression for item in iterable}                    # Basic
{expression for item in iterable if condition}       # With filter
```

### Lambda Functions
```python
lambda parameters: expression                         # Anonymous function
map(lambda x: x**2, numbers)                        # Apply to all items
filter(lambda x: x > 0, numbers)                    # Filter items
```

### Unpacking
```python
a, b = tuple_or_list                                 # Unpack sequence
*args, last = sequence                               # Extended unpacking
first, *middle, last = sequence                     # Multiple unpacking
```

### F-string Formatting
```python
f"Hello {name}"                                      # Basic
f"Value: {value:.2f}"                               # Format numbers
f"Result: {expression}"                             # Expressions
f"{value:>10}"                                      # Right align in 10 spaces
f"{value:<10}"                                      # Left align in 10 spaces
f"{value:^10}"                                      # Center in 10 spaces
```

### Slicing
```python
sequence[start:end]                                  # Basic slice
sequence[start:end:step]                            # With step
sequence[:end]                                       # From beginning
sequence[start:]                                     # To end
sequence[:]                                          # Full copy
sequence[-1]                                         # Last item
sequence[-n:]                                        # Last n items
sequence[::2]                                        # Every second item
sequence[::-1]                                       # Reverse
```

### File Operations
```python
with open(filename, 'r') as file:                   # Read file
    content = file.read()

with open(filename, 'w') as file:                   # Write file
    file.write(content)

with open(filename, 'a') as file:                   # Append to file
    file.write(content)
```

### Error Handling Patterns
```python
try:
    result = risky_operation()
except SpecificError as e:
    print(f"Specific error: {e}")
except Exception as e:
    print(f"General error: {e}")
else:
    print("No error occurred")
finally:
    print("Cleanup code")
```

This quick reference provides all the essential syntax and methods available in the Python learning project. Use it as a handy cheat sheet while working through the notebooks or writing your own Python code.