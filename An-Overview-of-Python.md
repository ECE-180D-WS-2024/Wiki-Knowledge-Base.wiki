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
```

```