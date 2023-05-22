# Learning Python Basics in CardStock

## Basic types
int: 5, 1000, -2
float: 3.1415, 1000.0, 0.5
string: "Hello", "CardStock", "100 is a number"
list: [1,1,2,3,5], ["Bob", "Jane", "Gandalf"]
object: oval_1, card, stack, label_1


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