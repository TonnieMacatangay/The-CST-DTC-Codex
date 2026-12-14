---
tags:
  - BCIT
  - CST
  - COMP1510
Date Created: 2026-10-01 14:32
---
# Intro
```Python
if __name__ == "__main__":
	main()
```
The `if` statement checks for `__main__`, as this is what python internally calls every python file.
If instead, we're importing a `.py` file (or a module), then the above if statement is false, and the imported `.py` file's main() function does not run!

15 and 20 lines max for functions for us right now.
# Issues
If you and someone else submits something and only variable names have changed, it's cheating.
# Scope
In programming, is where a variable can be used. Different levels: 
1) Built-in scope (available everywhere in the programming language)
2) Global scope 
3) Local scope
4) Block scope

#'s 2,3,4 are called name spaces. If something is defined outside the function, we can use it, but we cannot use something within a function from the outside.

## Built-in scope
Anything from the built-in module. Run `dir (__builtins__)` in python interpreter to see this list.

## Global Scope
If you declare a variable outside functions. 
Functions can see built-in identifiers and other functions/variables 
> Dangerous! Do not create global variables in programming interview!!! Or even in this course!!!

If you attempt to assign a value to a global variable, without declaring it's a global variable within a function, you've just created a new local variable within that function that doesn't actually change the global variable.

Constants are the only exception.
## Local Scope
Means "inside a function".
Invisible outside the function. After we're finished with the function, anything this function creates on the stack is removed/deleted.
However, if you `return` anything done within a function, then we get to keep this. 

## Pass-by-value
Python is a pass-by-value language! 
```Python
x = 5

def f():
	# You need 'global x' to actually change 'x'
	x = 9 # This is called shadowing!!! AVOID!
	print(x)
	
print("Before f: x =", x)
f()
print("After f: x =", x)
```
## Takeaways
1) Minimize scope. Do not declare a variable until we need it! This is something C developers do(?)

## Constants
> We call them variables, because they vary

Sometimes however, we want a variable to remain.
```Python
import ...

ACCELERATION_MPS2 = 9.8
```

To declare constants: Just create a function, and return the constant.
```Python
def avogadro_constant():
	return 6.02e23
```

## Block Scope
Indented lines of code - e.g., when indenting lines for an if statement.

---
Grace Hopper
When they built a computer, they connected all wires, then ran a program. Grace sent her students to build a computer. And one of the students found a moth jammed between two relays which shorted the computers. They "found a bug" and then taped it to a log book.
Apocrypha - part of the bible is filled with good stories, but we're not sure if it's true/good

# Lab next week:
2 labs next week. Debugging - add breakpoints. Will show what's on the heap and what's on the stack. Then step forward, to let the next line of code run.

# Pair Programming
Proven that this leads to code magnitudes better than solo. But only sometimes when learning something new or when someone is struggling. Remember: driver does typing, while navigator will proof read, make sure no typos, makes sure style is met, etc.

Most popular way among new developers to debug is to add print statements, since you can just read and see what's going on. However, only problem is that we need to remove them!

# Walkthrough
Start with a piece of paper and a pencil. Start with first line of main function. Every time we assign or change a variable we write it down, cross it out, etc.

# Debugger
Debuggers exist for every language. Most important is that a debugger lets us set a breakpoint so we can monitor how the program runs step-by-step.

# Documenting Code
1/3 programming, 1/3 documentation, 1/3 testing
Students coming in don't know how to debug and how to comment code.

Python comments start with `#`. Use this sparingly. Only when you enter a block of code that may be confusing.
Code should tell you what the next five lines of code do (NOT HOW!).

Use docstrings (a portmanteau) to create "official" documentation.
Docstrings are wrapped in triple double quotes. The first thing inside every function.

example (see slides)

Note:
Use single verbs, not plural form (e.g., "print" instead of "prints")
:param number: what the parameter must be
:precondition: what the user must input for this function to work
:postcondition: what this function will do
:return: what this function will return

THIS IS MANDATORY STARTING WITH LAB 4!!!

# How do we access docstrings in Pythons?
Typical formats for our functions.py
```
VERY SHORT DOCSTRING - includes NAME, STUDENT #, and 1 sentence on what this file is for

CONSTANTS

FUNCTIONS
FUNCTIONS
...
FUNCTIONS

main():

if __name__ == "__main__":
	main()

```

HOMEWORK FOR THIS WEEKEND!!!
One of files in sample code
```python
>>> import functions
>>> print(functions.__doc__)
>>> help(functions)
>>> print(functions.my_function.__doc__)
>>> help(functions.my_function)
```
Should be able to explain what this slide will do.

# Doctest
Document test, written within the docstring.
We should have 2 or 3 doctests to illustrate how this function works and what the function will produce.
You could even run the doctest! (Just right click the doctest line and will saay if they pass of not)

QUIZ AND HOMEWORK- see the doctests on week 4 of the code bench. 
We must implement `doctest_excercise_total_length.py` (and the other ones, THERE SHOULD BE 4 FILES!!!) 
e.g.:
```
>>> function(parameter1)
```
Note: add a space after the `>>>` so it actually works.

Doctests also "gamify" the programming experience.

We cannot write doctests outside the docstring. We call those unit tests.

# Whitespace and Indentation
Incorrect use of whitespace:
`4+4`
`chris=42`
Better:
`4 + 4`
`chris = 42`

The whitespace "tokenizes" each line/string/etc. 
Not cheating to use a formatting, as long as the formatter matches our style guide.
`Ctrl + Alt + L` to auto-format. Use this before submitting!

Python is all about readability! This is number one (after correctness :P)!
If we want to worry about speed, this should be for when we write C

# Syntax
all about grammar 
Semantics of a program statement define what the statemet means (what it does).
A program is syntactically correct is not necessarily logically (semantically) correct
A program will always do what we tell it to do, not what we meant to tell it to do

# Python is interpreted (mostly)
1) Lexer - generates a stream of tokens using tokenizing rules. Tokens - characters separated by while space. `how old are you` is 4 tokens. `chris = 46` is 3 tokens. Sequence of tokens is sent to the parser, 
2) Parser reads these tokens, and if sees anything it doesn't like then it stops and tells us that the program won't execute unless we fix this syntax error. If everything is correct, it passes it to the compiler
3) Compiler creates Python bytecode (not readable by humans) file. We are using an IDE, so we don't have to worry about things. 
4) Interpreter reads line by line each of the statements in the bytecode file

# Errors
1) Parser may find syntax errors - scary for new developers. 
2) Interpreter may encounter run-time
3) ...

# Assertion:
Assertion: If we try to run a program that contains syntax errors, nothing happens!
Proof: place `print("Hello World"`...

# Runtime errors
causes your program to crash and burn. The most famous is to divide by zero.
Runtime errors are called exceptions.

# Logic errors (semantic errors)
Program executes, but doesn't crash. Hard to find. 


HOMEWORK:
`errors_demo.py` in codebench. Give it a read

# Early vs Later errors
Syntax errors are easy to spot earlier

Logic errors are later errors, something spotted maybe later on.

# Linter
A linter is a static analysis tool.
It analyzes code without running it, and flags likely problems (style violations, unused variables and imports, suspicious comparisons)
PyCharm has a built-in linter

# Testing Fundmentals
1) Format and organize code - use auto formatter if needed! Remove all yellow underlines. Look for a green checkmark
2) Document code - should help to reduce problems, etc.
3) Apply what you're learning about variables, scope, functions,
4) ...

IDE will mark dead code - delete this. 

# Testing Basics
- asdasd

# Boundary Conditions
- zero, one, full
- max/min
Disjoint
Equivalence - in each pile of possible values, we expect the function to work in the exact same way
Partitions(?)


Zero? 
Always ask if we should consider zero a positive or a negative number.

# Unit Testing
More detailed and language agnostic, compared to doctests

A unit is a testable part of an appliction.
For us, each unit will be a function.

It is just a piece of code that asserts that a function's output matches what we expect.
see `test_square.py` for a unit test
`assert` means to makea true statement.

Ensure all unit tests return "PASSED"

QUIZ - open book again, up to an including slide 52 of this week's slides.
Possibly we'll get questions from previous weeks to ensure we got the concept.