# An Overview of Python
## Introduction:
Python is one of the most used programming languages today, with over 17 million users across the globe. However, as large as this user base is, there are still many people who do not know the syntax, advantages, and disadvantages of using Python. As such, this article will give an overview of coding the most basic Python scripts, as well as when and why to use Python.

## History:
Python was developed by the Dutch programmer Guido Van Rossam in 1991 due to his frustrations with the programming language ABC (Munro 2024). When Python was being developed, its key features included it being an object-oriented language, a high-level language, and executable without the use of a compiler. For clarification, an object-oriented language is designed around objects, which are instances of a class that correspond to either real-world objects or abstract entities (Gillis 2021). Additionally, a high-level programming language is one that is portable, maintainable, and easier for programmers to understand and debug, in exchange for programmers having less control over memory management and efficiency (Beal 2022). These user-friendly characteristics show that Python was developed to be a language with simplicity and a good user experience.

## Getting Started:
In order to write Python code, a user first needs two things: an installation of Python, and a code editor.

To install Python, one can download the latest version for their operating system at [python.org/downloads/](http://python.org/downloads/).

To start writing Python, one needs to download a code editor from a variety of choices such as Visual Studio Code, Vim, GNU Emacs, and many others. Visual Studio Code is often recommended for its user-friendliness, large community of supportive users, and extensive customization options (Corrales 2023). Once a code editor is downloaded, a user simply needs to create a new file named {filename}.py in the editor, and they can begin coding.

## Fundamentals:
One fundamental concept of Python is variable instantiations. To instantiate a variable, one should follow such a syntax:

```
var1 = 10
var2 = "Hello!"
```

There are a couple key pieces of information that should be noted from these variable instantiations. For one, a variable can be named any combination of alphanumeric characters (including “_”), as long as the variable name does not start with a number. Additionally, a variable can store any data type, such as integers, floats, strings, booleans, etc. Finally, one should note that a variable cannot be declared without a value (W3Schools 2024).

Another fundamental concept of Python are operations, which perform logic on variables. These operations include assignment, addition, subtraction, multiplication, division, modulation, exponentiation, and comparisons (Geeks for Geeks 2024). Here is a chart showing how to perform all of these operations in Python:

### Mathematical Operations:
| Operator        | Syntax          | Description                                         |
|-----------------|-----------------|-----------------------------------------------------|
| Addition (+)    | `x + y`         | Adds two operands together                          |
| Subtraction (-) | `x - y`         | Subtracts the second operand from the first         |
| Multiplication (*) | `x * y`       | Multiplies two operands                             |
| Division (float) | `x / y`        | Divides the first operand by the second             |
| Division (floor) | `x // y`       | Rounds the result down to the nearest int           |
| Modulo (%)      | `x % y`         | Returns the remainder when the first operand is divided by the second |
| Exponent (**)   | `x ** y`        | Raises the first operand by the second

### Comparison Operations:
Operator | Syntax              | Description                                    
---------|---------------------|------------------------------------------------
Greater than (>)  | `x > y`     | Returns true if left operand is greater than right
Greater than or equal to (>=) | `x >= y` | Returns true if left operand is greater than or equal to right
Less than (<) | `x < y` | Returns true if left operand is less than right
Less than or equal to (<=) | `x <= y` | Returns true if left operand is less than or equal to right
Equivalence (==) | `x == y` | Returns true if left and right operand are equal
Un-equivalence (!=) | `x != y` | Returns true if left and right operand are unequal

## Syntax:
One key feature of Python’s syntax that differentiates it from other languages is its use of indents as part of its syntax. Where other languages would use indents purely as a means of increasing user readability, indents are essential in Python, as they indicate where blocks of code begin and end. For example, after any if statement, loop, or function declaration, an indent must be made in order to show which code belongs to the respective statement (W3Schools 2024).

Ex.
```
if 5 > 2:
  print("Five is greater than two!")
```

## Control Flow:
Control flow in Python comes in the form of if/else statements and loops.

If/else statements determine what code will be executed depending on whether the conditional statements read as True or False (Python Software Foundation 2024). Additionally, the comparison operators from earlier are used extensively in these statements.

Ex.
```
if b > a:
  print("b is greater than a")
elif a == b:
  print("a and b are equal")
else:
  print("a is greater than b")
```

As for loops, Python loops continue to execute code repeatedly while a conditional statement is True.

Ex.
```
count = 0
while (count < 3):
    count = count + 1
    print(count)
```
This is just one type of loop. There are others such as for loops and do while loops that follow the same principle.

## Functions:
Python functions are reusable pieces of code that can take in arguments, run operations on said arguments, and then return a value (W3Schools 2024). It’s important to note that there are different syntaxes for declaring and running a function, both of which are shown below:

Declaring ex:
```
def my_function(name):
  print("Hello from " + name)
```
Running ex:
```
my_function(“Nicholas”)
```
Functions can be created both with and without arguments. Additionally, there is no limit on the number of arguments that are inserted into a function. Functions also do not necessarily need to have a return value, as shown by the example provided.

## Classes:
Another key aspect of Python is its ability to instantiate classes. These classes are key to the object-oriented functionality of Python code (Ramos 2023). To instantiate a class, one should follow the syntax:
```
class Animal:
  def __init__(self, species, name):
    	self.species = species
	self.name = name
```
Again, there are a couple of important key points to take note of. For one, the __init__ function occurs every time a class is instantiated. Additionally, the “self” variable that is passed into __init__ represents an instance of the object itself. While other languages would hide this method, Python does not do that.

A variety of functionality can occur within the __init__ statement, but the most common is to instantiate class variables that will be used later. It’s also important to note that Python does not have private variables like other languages do. However, if one were to unofficially declare that a variable is private, they would lead its name with an underscore “_”.

Additionally, Python classes can have methods in addition to variables. To define a new method in Python, do the following:
```
class Animal:
  def __init__(self, species, name):
    	self.species = species
	self.name = name
  def get_name(self):
    print("This animal’s name is: " + self.name)
```
In order to access these methods and variables, one would follow a syntax like so:
```
cat = Animal(“cat”, 36)
print(cat.species)
cat.get_name()
```

## Data Structures:
Next, we will cover some common data structures in Python: lists, tuples, dictionaries, and sets. These data structures are great ways to organize and address data in an efficient manner (Python Software Foundation 2024). Below is a table with the syntax, benefits, and drawbacks of each data type:

| Data Type  | Description                                                                                                     | Syntax                         | Benefits                                     | Drawbacks                                                                                           |
|------------|-----------------------------------------------------------------------------------------------------------------|--------------------------------|----------------------------------------------|-----------------------------------------------------------------------------------------------------|
| List       | Holds an arbitrary number of objects of the same type. Allows dynamic resizing and mutable operations.          |Instantiation:<br> `my_list = []`<br>Adding element:<br>`my_list.append(element)`<br>Removing element:<br>`my_list.remove(element)`<br>Accessing element:<br>`my_list[index]` | - Dynamic size<br>- Ease of use<br>- Mutability       | - Potentially slower adding and removing operations                                                 |
| Tuple      | Holds a fixed number of objects of different types. Immutable after creation.                                   |Instantiation:<br> `my_tuple = (1, 2, 3)`<br>Adding element:<br>`my_tuple = my_tuple + other_tuple`<br>Accessing element:<br>`my_tuple[index]`       | - Uses less memory due to immutability      | - Cannot add or remove elements after instantiation                                                 |
| Dictionary | Holds unique unordered key-value pairs. Provides fast lookups but unordered data.                              |Instantiation:<br> `my_dict = {}`<br>Adding or changing key value pairs:<br>`my_dict[key] = 'test'`<br>Deleting key-value pairs:<br>`my_dict.pop(key)`<br>Accessing key-value pairs:<br>`my_dict[key]`            | - Quick lookup times<br>- Improves code readability | - Data is unordered<br>- Takes up more space than other data structures                           |
| Set        | Collection of unique unordered elements. Useful for checking membership and eliminating duplicates.             |Instantiation:<br> `my_set = {}`<br>Adding elements:<br>`my_set.add(element)`<br>Removing elements:<br>`my_set.remove(element)`                           | - Relatively fast search time<br>- Preserves unique values by avoiding duplication               | - Data is unordered<br>- Can use more memory than other data types                                 |

Please note that there are ways to manipulate these data types beyond what was described here. If curious, one can view these methods at python.org.

## Running Python code:

To run Python code, one can either execute the Python commands listed above directly in the command line, or by creating a .py file and running that file in the command line. If one were to create a .py file, the syntax would look like:
```
C:\path python myfile.py
```

## Conclusion:
This brief tutorial covered Python syntax, data types, variable assignments, operations, control flow, functions, data structures, and running Python programs. While there are other features of Python that were not covered such as file handling, error handling, and lambda functions, the fundamentals provided in this article will allow for users to easily transition into  more advanced topics once they get some practice. If users would like to improve their Python skills, there is a large community of Python users on the internet. Additionally, nothing beats getting some practice by building some simple Python applications.

## Sources:
https://www.webopedia.com/definitions/high-level-language/

https://www.developer.com/languages/visual-studio-code-review/

https://www.geeksforgeeks.org/python-operators

https://www.techtarget.com/searchapparchitecture/definition/object-oriented-programming-OOP

https://www.britannica.com/technology/Python-computer-language

https://docs.python.org/3/tutorial/controlflow.html

https://docs.python.org/3/tutorial/datastructures.html

https://realpython.com/python-classes/

https://www.w3schools.com/python/python_functions.asp

https://www.w3schools.com/python/python_syntax.asp

