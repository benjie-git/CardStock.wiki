# Learning Python Basics in CardStock

## Basic types

Every piece of data in python has a type.  It could be:
- an int (integer / whole number) like 1, 124, or -7.
- a float ("floating point" number with a decimal part) like 0.2, 1.5, 3.1415, etc.
- a string (arbitrary text, contained in either single or double quotes) like "CardStock", 'This is some text', "I'm a double quoted string with a single quote (apostrophe) inside because a stray single quote inside of a single-quoted string confuses python!"
- a list (a list of other pieces of python data) like [1, 2, 3], ["Anne", "Bob", "Clint", "Doug"], [28, "word", 1.5, [1, 2, 3]]
- other types we'll get into later like a dictionary, function, bytes
- or in CardStock, a CardStock object, like Button, Oval, TextLabel, etc.


## Convert types
int("100") == 100
str(57) == "57"
int(12.5) == 12


## Get a property of an object
oval_1.fill_color
label_1.text


## Expressions
4 + 7
"Hello" + " friend"
label_1.text + " BEEP"
int(field_1.text) + 1
str(age) + " years old"


## Set a value
x = 2
oval_1.fill_color = "red"
label_1.text = "Hello friend"


## Change a value
x = x + 1, x += 1
field_1.text = int(field_1.text) + 1
field_1.text += ", and this"


## Check a value
if x == 3:
   alert("x is three!")

if field_1.text == "Hello friend":
   print("Enter")
else:
   print("Nope")

if key_name == "Right":
   oval.position.x += 10
elif key_name == "Left":
   oval.position.x -= 10
else:
   print("Why'd you press " + key_name)


## Make a list
odds = [1, 3, 5, 7, 9]
print([2, 4, 6])
names = ["Jonas", "Martha", "Magnus"]
ovals = [oval_1, oval_2, oval_3]


## Do something for each item in a list
for num in odds:
   print(num)

for oval in ovals:
   oval.fill_color = "red"


## Do something a set number of times
for i in range(10):
   print(i)