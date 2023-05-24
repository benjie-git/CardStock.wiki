# Learning Python Basics in CardStock

(Please note that this doc is a work-in-progress.)

This doc is designed for two types of people.
Please click on the link below that best describes you:
* [I'm new to programming](#lightening-Speed-Crash-Course-in-Python-for-Beginners)
* [I'm a programmer who's new to Python](#python-for-programmers)

## Lightening-Speed Crash-Course in Python for Beginners

When you write code in CardStock, you're writing Python code.  CardStock defines
many CardStock-specific things, including CardStock object types like Button, 
TextField, Oval, etc, and functions to help your stack do things, like 
goto_card() and alert().  All of these CardStock-specific things are explained
in the [CardStock Reference](Reference). But in order to understand how 
everything fits together, you'll want to learn some basics of Python.


### Stuff, and Types of Stuff

Most programs largely consist of manipulating the values of things.  For example:
- Setting the title of a button
- Getting the text that a user typed into a TextField
- adding 100 to the score variable in your game

Every value (piece of data) in python has a type.  It could be:
- an __int__ (integer / whole number) like 1, 124, or -7.
- a __float__ ("floating point" number with a decimal part) like 0.2, 2.0, 1.5, 3.1415, etc.
- a __string__ (arbitrary text, contained in either single or double quotes) like "CardStock", 'This is some text', "I'm a double quoted string with a single quote (apostrophe) inside because a stray single quote inside of a single-quoted string confuses python!"
- a __list__ (a list of other pieces of python data) like [1, 2, 3], ["Anne", "Bob", "Clint", "Doug"], [28, "word", 1.5, [1, 2, 3]]
- other types that you can learn more about later, like a __dictionary__, __function__, __bytes__, other objects
- or in CardStock, values can be CardStock objects, like a __Card__, __Button__, __Oval__, or __TextLabel__, etc.


### Storing and Using Your Stuff

When programming, you often need to store a value for later.  To do this, you
create a variable.  A variable is basically a named container that holds a value.
You can make a variable and set its value just by using the assignment operator (`=`):
```python
# Text after a # sign is called a comment.  It's just for people to read, and is ignored by Python
x = 5            # This sets the new variable x to the number 5
y = "Hello"      # This sets the new variable y to the string "Hello" 
z = [1, 2, 3]    # This sets the new variable z to a list of ints
```

Then, later in your code, when you want to use, check, or modify this value, you can just use 
the variable name instead of the value itself.  Some examples:

```python
x = 5
x = x + 1  # This sets x to be one more than the current value of x, so x is now 6

name = "Ben"   # The new variable name now holds the string "Ben"
name = name + "is great."  # name now holds "Benis great."  Oops!  We should have included a space before is
name = "Jane"
name = name + " is great."  # note the leading space.  The variable name now holds "Jane is great."
```

Variable names are usually just letters or words, but can also contain underscores `_` and 
numbers, as long as the name doesn't start with a number.  Dash is not allowed either, since 
Python will think you are subtracting. And you should avoid naming variables using any 
built-in python keywords like if, str, int, list, etc.

Some good variable names include: `i, x, names, bird_color, oval_1`

Some bad/broken/not-allowed names include `str, list, 12monkeys, bird-color` 


### Combining Stuff

You got a sneak peek at expressions in the previous section, with examples like `x = x + 1`
Expressions are combinations of values, variables, and operators that produce a result.
They are the first step in building up code, and are used to perform calculations and make 
decisions.

Operators are symbols or special keywords that perform operations on values or variables. 
Python supports various types of operators, including arithmetic, comparison, logical, 
and assignment operators. Here are a few examples:

- Arithmetic operators:
  - `+` (addition), `-` (subtraction), `*` (multiplication), `/` (division)
- Comparison operators:
  - `==` (equal to), != (not equal to), `<` (less than), `>` (greater than), <= (less than or equal to), >= (greater than or equal to)
- Logical operators:
  - `and`, `or`, `not`
- Assignment operators:
  - `=` (assign), `+=` (increment), `-=` (decrement), `*=`, `/=`

Note that like many programming languages, Python uses a single `=` to mean assignment (setting a variable), 
and uses a double `==` to compare two values and check if they are equal.

Some examples:
```python
x + 9     # 9 more than the current value held in the variable x
(7+x)/2   # half of the sum of 7 plus whatever is in x
"Hi " + name  # "Hi Ben" if name is "Ben", or "Hi Jane" if name is "Jane", etc.
x == 9    # True if x is 9, otherwise False
x < 7     # True if x is less than 7, False if x is 7 or more
x == 7 and name == "Ben"  # True only if x is 7 and also name is "Ben", otherwise False

total = x + y + z  # Adds the values in x, y, and z, and stores them into total
isHi = (x == "Hi") # sets the variable isHi to True if x holds the string "Hi", otherwise to False

a += 5   # Adds 5 to a.  Same as a = a + 5
a -= 10  # Subtracts 10 from a.  Same as a = a - 10
a *= 10  # Multiply a by 10
a /= 2   # Divide a in half
```


### Functions

Using functions, and eventually writing your own functions, are important parts of programming.
They allow you to group some code together and give it a name, which can make your code more 
organized, modular, and reusable.  Functions can take input called arguments, and return a 
result called a return value.  For example, you might have a function
called double_it(n), that takes a number n and returns double that number.  Then you could write:

```python
x = double_it(4)  # x is now 8
x = double_it(x)  # x is now 16

z = double_it( double_it(1) )  # 1 got doubled to 2, which got doubled to 4, and stored in z
```

Python has many built-in functions to do various useful things.  Some examples are:
- `len(x)`: it takes a container like a list, or a string, and returns the length of that thing.
For example `len("Hello")` returns 5, and `len([1,2,3])` returns 3.
- `int(x)`: takes whatever you give it, and try to turn it into an int.  If you give it a
float value like `int(4.1)` it gets rounded and you'll get back 4.  If you give it a string like int("72") you'll get 
back the int 72.  If you give it something else like int("hello"), you will get an error.
- `str(x)`: takes whatever you give it, and try to turn it into a string.  str(12) will give you
the string "12".
- `max(a, b, ...)`: If you give max() a list of numbers, you get back the biggest one.
- `min(a, b, ...)`: If you give min() a list of numbers, you get back the smallest one.
- `range(n)`: Returns a list(ish) of numbers from 0 through n-1.  So `range(4)` returns the 4 items [0, 1, 2, 3]. 
This sounds weird at first, but is very useful when we get to for loops.

### Parts of Stuff

Many types of objects, like strings, lists, and CardStock objects, have internal parts that 
are accessible as properties and methods.  A property is like a variable that is part of the 
object, and a method is like a function that's built into the object.  You access any of these 
parts of an object using dot notation, by adding a . after the object name, followed by the 
property or method name.  Basically you can think of the dot as letting you dig into a part of
the object.

This is the most basic way that your code will interact with CardStock objects, as you can see in some 
of the following examples.

```python
num_list = [12, 6, 110, 1, 4]
num_list.sort()  # Calls the sort() list method on num_list, which now holds [1, 4, 6, 12, 110]

name = "Ben"
name = name.lower()  # Calls the lower() string method on name, which now contains "ben"

test_button.title = "Click Me"  # Sets the test_button CardStock button object's title to "Click Me"

card.fill_color = "red"  # Sets the CardStock card's background to bright red

field_1.text = field_1.text + "Here's some more text."
# Added more text to the end of the contents of field_1

oval_1.hide()  # Makes the oval_1 object disappear
image_1.flip_vertical()  # flips the image object image_1 vertically, so the image appears upside down.
```


### Making Choices

Programs very often need to make decisions about whether or not to do things,
or which thing to do.  To do this, we use Python's `if`, `elif`, and `else` statements.

We can use the `if` statement to run some lines of code only if an expression
results in a True value, and the `else` statement to run other code otherwise.
The `elif` statement is a combination of else and if, and lets you chain a bunch of `if`
statements together.  As in: if x is 1, do this, or else if x is 2, do this, or else if x is 3, 
do this, or else if none of those were true, do this instead.


```python
if x == 3:  # Note the : colon and the indentation below
    # The indented code only runs if x == 3 results in True, which means it only runs when x is 3
    print("x is three!")

    
if name == "Ben":
    # This runs if name is "Ben"
    response = "Hi Ben, welcome back!"
else:
    # This runs whenever name is anything other than exactly "Ben"
    response = "Hi " + name + ". I don't believe we've met."
    # Sets response to, for example, "Hi Jane. I don't believe we've met."


if key_name == "Right":
    # If the user just pressed the Right arrow key
    position += 10  # Increases position by 10.  Note the shorthand! x += 1 is equivalent to x = x + 1
elif key_name == "Left":
    # If the user just pressed the Left arrow key
    position -= 10
elif key_name == "Space":
    # If the user just pressed the Space bar
    position = 0
else:
    # If the user just pressed anything else
    response = "Why'd you press " + key_name
```



### Do stuff lots of times (Loops!)

Another common thing that programs need to do, is run the same code a bunch of times.  Either 
once for each item in a list, a set number of times, or until we reach a target.  Python gives 
us two main ways to do this: The `for` loop and the `while` loop.

A `for` loop runs the code inside it once for each item in a list.  It takes a list, and also a 
variable name to use to hold each item in the list, one at a time, changing each time it loops
back through the code.

```python
odds = [1, 3, 5, 7, 9]
# loop through odds, running the indented code below once for each item in odds, and setting
# the variable num to each item in the list, one by one.
for num in odds:
    alert(num)   # This line runs 5 times, with num set to 1 the first time, then 3, etc.
# The above code shows an alert that says 1, then an alert that says 3, 
# then one more each for 5, 7, and 9.


total = 0  # set up a value to hold the total
for num in odds:
    # this code runs once for each number in odds
    total += num  # Shorthand for total = total + num
# At the end of the loop, total holds 25 (the sum of all the elements in odds)


ovals = [oval_1, oval_2, oval_3, oval_4]  # A list of CardStock oval objects
for oval in ovals:
    # Sets each oval's fill_color to "red"
    oval.fill_color = "red"

    
# You can also use the range() function to create a list of a specific size for us to loop through
for i in range(10):
    # Runs this code 10 times,  with i set to each of: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
    field_1.text += str(i)  # Adds the string version of the number to the end of field_1's text
# At the end of the loop, we've added "0123456789" to the end of field_1.text
```

The `while` loop on the other hand, is like a loop with a built-in `if` statement.  You tell
it to keep looping while something remains True.  As soon as the thing stops being True, the
loop will stop repeating.  For example:

```python
i = 0  # start variable i at 0
while i < 4:  # keep looping while i < 4
    print(i)
    i += 1   # Increment i by 1
print("Done")

# When Python first arrives at this while loop, i is 0, so i is definitely less than 4
# So we enter the loop.  We print 0, and then set i to 1.  This round of the loop is done, so
# we go back to the top of the while loop again and check if i is still less than 4.  It is!
# So we enter the loop again.  We print 1, and then add 1 more to i, so it is now 2. 
# We then check again, and yes, i < 4, so we print 2, and set i to 3.
# We then check again, and yes, i < 4, so we print 3, and set i to 4.
# Now when we get back to the top of the while loop and check if i < 4, that check is False!
# 4 is not less than 4.  So Python ends the loop, and moves on to whatever code comes next,
# in this case, printing Done.
```


### Getting Other Stuff

Python has the very basics built in, but when you want to do something a bit fancier, you
might need to pull in other parts of Python.  These other parts are called modules, and you
can load them so that they are accessible to your code using the `import` statement.  Here
are a few examples:

Here are two ways to import the same function to generate random numbers:
```python
# This imports the whole random module.
# We'll use dot notation later to get at the individual parts of the module.
import random

# This opens an alert with a random int from 1-100, different each time!
alert( random.randint(1,100) )  # calls the randint function from the random module we imported
```

```python
# But if you prefer, you can just import the one function you need from a module
from random import randint

# This opens an alert with a random int from 1-100, different each time!
alert( randint(1,100) )  # calls the randint function we imported 
```

Here are some useful math functions:
```python
import math

math.sqrt(25)   # returns 5, the square root of 25
math.pi         # returns 3.141592653589793
math.ceil(1.2)  # the ceil() function just rounds up, so this returns 2
math.floor(1.8) # the floor() function just rounds down, so this returns 1
```


### Conclusion

Python is an extremely rich language, with tons more to learn about, including other useful
built-in types (dictionary, bytes), tons of modules, both built-in and installable (random,
os, sys, file, json, requests), error handling (try except), and cool tricks to build lists 
in interesting ways (list comprehension). But this should already be enough to get you started!



## Python for Programmers

Ok, so you're already a programmer.  Maybe you use JavaScript, C, Swift, or Z80 assembly. 
You're probably just looking to learn what's different about Python, how the basics work, 
and where to get more info.

Python uses colons and leading whitespace indentation (traditionally spaces) to indicate code blocks,
instead of using curly braces.
```python
a = 1
b = 2
if a < b:
    print("a is smaller")
else:
    print('b is smaller')
```

Python is more strict about types than JavaScript, but less so than C.  You can
define variables on the fly, and without type information, and change what types they hold as you go.
But most functions and operators want specific types, and will complain (raise an error)
if they get the wrong type.

```python
x = None
print(x is None)  # True

x = 1
print(x+1)  # 2

x = "Hi"
print(x+1)  # TypeError: can only concatenate str (not "int") to str
```

Simple/immutable arguments to functions are passed by value, so changing the value of a simple argument inside a 
function does not change its value outside the functions.  But bigger objects like lists and dictionaries
that are mutable, are passed in as references, so changes to them inside a function will change the original.

Strings in Python are immutable, so anything you do that changes a string is actually giving you a 
new string.

Python also lets you get slices (sub-sections) of iterable things like lists and strings easily.
You can use square brackets like for normal array indexing, but give 2 values separated by a colon,
to give start and end indices.  You can even omit the start or end value to mean from the start, or to the end.

```python
s = "Hello" + " " + "World!"  # "Hello World!"
s[:2]  # "He"
s[7:9]  # "or"
"'" + s[1:]  # "'ello World!"
```

The python for loop is more like a foreach, where it loops through each item in a list.

```python
ovals = [oval_1, oval_2, oval_3, oval_4]  # A list of CardStock oval objects
for oval in ovals:
    oval.fill_color = "red"
```

To get something more like a c-style for loop, you can loop through each item in a range of values.

```python
for i in range(4):
    print(i)
```
gives you:
```python
0
1
2
3
```

Or to get the same result with a while loop:
```python
i = 0
while i < 4:
    print(i)
    i += 1   # Note the lack of a ++ operator.  It does not exist in python.
```

Another fun Python feature is list comprehension.  It allows you to apply
an expression to each element in a list (or even a dictionary).

```python
a = [1,2,3,4,5]
print( [i*2 for i in a] )  # [2, 4, 6, 8, 10]

b = {"a": 1, "b": 2, "c": 3, "d": 4, "e": 5}
c = {v:k for k,v in b.items()}
print( c )  # {1: "a", 2: "b", 3: "c", 4: "d", 5: "e"}

print( [c[i] for i in a]  )  # ["a", "b", "c", "d", "e"]
```

