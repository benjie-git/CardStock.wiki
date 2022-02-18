<span id="#top"></span>

# CardStock v0.9.8 Reference

Below is a full listing of the CardStock-specific variables, functions,
objects, methods and events available to you in your CardStock code.
Additionally, you can import other python packages and use them however
you'd like, to make network connections, control other software or
hardware, or perform other calculations. For more information on how to
use CardStock, see the CardStock Manual in the Help menu.

  
  

------------------------------------------------------------------------

<span id="#dataTypes"></span>

## Data Types Used in CardStock

These are the data types used by the properties, functions, and events
in CardStock.

| Type                                                                              | Description                                                                                                                                                                                                                                   |
|:----------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *bool*                                                                            | A bool or boolean value holds a simple True or False.                                                                                                                                                                                         |
| *int*                                                                             | An int or integer value holds any whole number, positive or negative.                                                                                                                                                                         |
| *float*                                                                           | A float or floating point value holds any number, including with a decimal point.                                                                                                                                                             |
| *string*                                                                          | A string value holds text.                                                                                                                                                                                                                    |
| *list*                                                                            | A list value is a container that holds a list of other values.                                                                                                                                                                                |
| *dictionary*                                                                      | A dictionary value is a container that holds named items, as key, value pairs.                                                                                                                                                                |
| *point*                                                                           | A point value is like a list of two numbers, x and y, that describes a location in the card. For a point variable p, you can access the x value as p\[0\] or p.x, and the y value as either p\[1\] or p.y.                                    |
| *size*                                                                            | A size value is like a list of two numbers, width and height, that describes the size of an object in the card. For a size variable s, you can access the width value as s\[0\] or s.width, and the height value as either s\[1\] or s.height |
| *object*                                                                          | An object value can hold any CardStock object, like a button, card, or oval.                                                                                                                                                                  |
| *button, textfield, textlabel, webview, image, oval, rect, roundrect, poly, line* | A value of any of these types holds a CardStock object of that specific type.                                                                                                                                                                 |

  
  

------------------------------------------------------------------------

<span id="#globalVars"></span>

## Global Variables

These global variables are available in all of your event code. There
are also variables for each object on the current card. And you can
access objects on other cards as, for example, stack.card_3.button_1.

| Variable | Type     | Description                                                                                                                                     |
|:---------|:---------|:------------------------------------------------------------------------------------------------------------------------------------------------|
| card     | *card*   | The **card** is the object that represents the currently loaded card in your stack. You can access the objects on this card as card.objectName. |
| self     | *object* | In any object's event code, **self** always refers to the object that contains this code.                                                       |
| stack    | *stack*  | The **stack** is the object that represents your whole program. You can access cards in this stack as stack.cardName.                           |

  
  

------------------------------------------------------------------------

<span id="#globalFuncs"></span>

## Global Functions

These global functions are available in all of your event code.

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Alert(message)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>message</strong>:<em>any</em> - Text to
show in the Alert dialog.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Shows an alert dialog to the user, with the
<strong>message</strong> you provide, and offers an OK button.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AskText(message, defaultResponse)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>message</strong>:<em>any</em> - Alert
text to show in the dialog.<br />
<strong>defaultResponse</strong>:<em>any</em> - An optional default
value to pre-fill the result field.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>string</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Shows an alert dialog to the user, with the
<strong>message</strong> you provide, and a text field to enter a
response, along with Ok and Cancel buttons. Returns the user-entered
text in the response field if the Ok button is clicked, or None if
Cancel is clicked.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AskYesNo(message)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>message</strong>:<em>any</em> - Text to
show in the dialog.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>bool</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Shows an alert dialog to the user, with the
<strong>message</strong> you provide, and offers Yes and No buttons.
Returns True if Yes is clicked, and False if No is clicked.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">BroadcastMessage(message)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>message</strong>:<em>string</em> - This
is the message to send.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Sends the <strong>message</strong> to this card,
and all objects on this card, causing each of their OnMessage events to
run with this <strong>message</strong>.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Color(r, g, b)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>r</strong>:<em>float</em> - The red
component of the color as a number from 0.0 to 1.0.<br />
<strong>g</strong>:<em>float</em> - The green component of the color as
a number from 0.0 to 1.0.<br />
<strong>b</strong>:<em>float</em> - The blue component of the color as a
number from 0.0 to 1.0.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>string</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns an HTML color string of the form
'#rrggbb'. For example <strong>Color(1, 0, 0)</strong> returns '#FF0000'
which is bright red.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Distance(pointA, pointB)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>pointA</strong>:<em>point</em> - One
location on the card.<br />
<strong>pointB</strong>:<em>point</em> - Another location on the
card.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>float</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Return the distance between
<strong>pointA</strong> and <strong>pointB</strong>.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">GetMousePos()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>point</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns the current position of the mouse,
whether or not it is inside of the stack window. This point's x and y
values can be negative, if the mouse is to the left or below the bottom
left corner of the stack window.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">GotoCard(card)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>card</strong>:<em>(object, string, or
int)</em> - A card object, a card name, or the number of a card to go
to.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Goes to the card passed in as
<strong>card</strong>, the card with the name passed in as
<strong>card</strong>, or the card number passed in as
<strong>card</strong>. This sends the OnHideCard event for the current
card, and then the OnShowCard event for the new card, or does nothing if
there is no card with that name or number.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">GotoNextCard()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Goes to the next card in the stack. If we're
already on the last card, then loop back to the first card. This sends
the OnHideCard event for the current card, and then the OnShowCard event
for the new card.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">GotoPreviousCard()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Goes to the previous card in the stack. If we're
already on the first card, then loop back to the last card. This sends
the OnHideCard event for the current card, and then the OnShowCard event
for the new card.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">IsKeyPressed(keyName)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>keyName</strong>:<em>string</em> - The
name of the key to check.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>bool</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns <strong>True</strong> if the named
keyboard key is currently pressed down, otherwise returns
<strong>False</strong>.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">IsMouseDown()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>bool</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Returns <strong>True</strong> if the left mouse
button is currently pressed down, otherwise returns
<strong>False</strong>.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Paste()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>list</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Pastes any CardStock objects in the clipboard
from a previous Copy or Cut command onto the current card, and returns a
list of these pasted objects.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">PlaySound(file)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>file</strong>:<em>string</em> - This is
the filename of the .wav format audio file to play, relative to where
the stack file lives.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Starts playing the .wav formatted sound file at
location <strong>file</strong>.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Point(x, y)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>x</strong>:<em>float</em> - The x
(horizontal) part of this point.<br />
<strong>y</strong>:<em>float</em> - The y (vertical) part of this
point.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>point</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns a point object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Quit()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Stops running the stack, closes the stack window,
and exits the stack viewer program.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">RunAfterDelay(duration, func, *args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - Number
of seconds to delay.<br />
<strong>func</strong>:<em>function</em> - A function to call after the
delay.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>func</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">This function lets your program continue running
while a timer waits for <strong>duration</strong> seconds, and then runs
the functions <strong>func</strong>, passing it any additional
argumentss you add after <strong>func</strong>. Movements, animations,
and user interaction will all continue during this time.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">RunStack(filename, cardNumber, setupValue)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>filename</strong>:<em>string</em> - The
path to a stack file to run<br />
<strong>cardNumber</strong>:<em>int</em> - An optional card number of
the new stack to start on. This defaults to card number 1, the first
card.<br />
<strong>setupValue</strong>:<em>any</em> - An optional value to pass
into the new stack.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>any</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Opens the stack at the path given by the
<strong>filename</strong> argument, and optionally starts on the card
number specified by the <strong>cardNumber</strong> argument. If you
include a <strong>setupValue</strong> argument, this will be passed into
the new stack, which can access it by calling
<strong>stack.GetSetupValue()</strong>. The <strong>RunStack()</strong>
call waits until the new stack exits by calling
<strong>stack.Return(returnVal)</strong>, and then this
<strong>RunStack()</strong> call returns that returnVal value, or None
if no returnValue was given.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Size(width, height)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>width</strong>:<em>int</em> - The width
(horizontal) part of this size.<br />
<strong>height</strong>:<em>int</em> - The height (vertical) part of
this size.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>size</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns a size object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">StopSound()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Stops all currently playing sounds.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Time()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>float</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns the time in seconds since 'The Unix
Epoch', midnight UTC on January 1st, 1970. That date doesn't usually
matter, since most often, you'll store the time at one point in your
program, and then compare it to the new time somewhere else, to
determine the difference.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Wait(duration)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - Number
of seconds to delay.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Delays the program from running for
<strong>duration</strong> seconds. No movements or animations will
happen during this time.</td>
</tr>
</tbody>
</table>

  
  

------------------------------------------------------------------------

<span id="#object"></span>

## All Objects

Many properties, methods, and events apply to objects of all types, so
we'll list those all here just once. Access an object's properties or
methods as, for example, objectName.size or objectName.Focus()

  
  
<span id="#object.props"></span>

### Properties

| Property  | Type         | Description                                                                                                                                                                                                                                                                                                                             |
|:----------|:-------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| center    | *point*      | The **center** property is a point value that describes where on the card this object's center point is. The first number, **x**, is how many pixels the object's center is from the left edge of the card. The second number, **y**, is how far up from the bottom. This value is not stored, but computed based on position and size. |
| children  | *list*       | **children** is the list of objects that this object contains. A stack has children that are cards. A card and a group can both have children objects. Other objects have no children.                                                                                                                                                  |
| data      | *dictionary* | Every object has a **data** property. It is a dictionary that allows you to persistently store arbitrary data in any object within a stack that has **canSave** set to True.                                                                                                                                                            |
| hasFocus  | *bool*       | **True** if this object is focused (if it is selected for typing into), otherwise **False**. This value is not settable, but you can call the method Focus() to try to focus this object.                                                                                                                                               |
| isVisible | *bool*       | **True** if this object **isVisible**, or **False** if it is hidden. If this object is in a group that has been hidden, this object's **isVisible** property will be **False** as well.                                                                                                                                                 |
| name      | *string*     | Every object has a **name** property. These are forced to be unique within each card, since these become the names of your object variables that you access from your code. From your code, you can get an object's name, but you can not set it.                                                                                       |
| parent    | *object*     | **parent** is the object that contains this object. For most objects, it is the card, unless this object has been grouped, in which case its **parent** is the group object A card's **parent** is the stack. The stack has no **parent**, so stack.parent is **None**.                                                                 |
| position  | *point*      | The **position** property is a point value that describes where on the card this object's bottom-left corner is'. The first number, **x**, is how many pixels the object is from the left edge of the card. The second number, **y**, is how far up from the bottom.                                                                    |
| rotation  | *float*      | This is the angle in degrees clockwise to rotate this object. 0 is upright. Note that not all objects can be rotated. Card and stack objects can not rotate, and text fields, web views, and buttons can't rotate either.                                                                                                               |
| size      | *size*       | The **size** property is a size value that describes how big this object is on screen. The first number, **width**, is how wide the object is, and the second number, **height**, is how tall.                                                                                                                                          |
| speed     | *point*      | This is a point value corresponding to the current speed of the object, in pixels/second in both the **x** and **y** directions.                                                                                                                                                                                                        |
| type      | *string*     | Every object has a **type** property. It will be one of 'button', 'textfield', 'textlabel', 'webview', 'image', 'line', 'oval', 'rect, 'roundrect', 'poly', 'stack', 'card', 'group'. Your code can get this value, but not set it.                                                                                                     |

  
  
<span id="#object.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimateCenter(duration, endPosition, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endPosition</strong>:<em>point</em> - the destination center
position at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates the movement of this object
from its current position to have its center at
<strong>endCenter</strong>, over <strong>duration</strong> seconds. When
the animation completes, runs the <strong>onFinished</strong> function,
if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AnimatePosition(duration, endPosition,
onFinished, *args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endPosition</strong>:<em>point</em> - the destination
bottom-left corner position at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Visually animates the movement of this object
from its current position to <strong>endPosition</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimateRotation(duration, endRotation, forceDirection,
onFinished, *args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds to run the animation<br />
<strong>endRotation</strong>:<em>int</em> - the final rotation angle in
degrees clockwise at the end of the animation<br />
<strong>forceDirection</strong>:<em>int </em> - an optional hint to tell CardStock which direction you want the object to rotate.  A positive value forces clockwise rotation, and a negative value forces counter-clockwise.<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates changing this object's
<strong>rotation</strong> angle to <strong>endRotation</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AnimateSize(duration, endSize, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endSize</strong>:<em>size</em> - the final size of this object
at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Visually animates the <strong>size</strong> of
this object from its current size to <strong>endSize</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">ChildWithBaseName(baseName)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>baseName</strong>:<em>string</em> - The
beginning of the name of the child object to find.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>object</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns this object's first child object whose
name starts with <strong>baseName</strong>. For example, if you have
multiple group objects that each contain one button, named button_1,
button_2, etc.,then you can call each group's
group.ChildWithBaseName('button') to get that group's button
object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Clone(...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>...</strong> - optionally set more
properties here. For example, include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>object</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Duplicates this object, and updates the new
object's name to be unique, and then returns the new object for you to
store into a variable.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Copy()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Copies this object onto the clipboard, just like
the Edit menu Copy command.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Cut()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Copies this object onto the clipboard and then
deletes it, just like the Edit menu Cut command.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Delete()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Deletes this object. Like Cut, but the object
does not get copied to the clipboard.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">FlipHorizontal()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Flips the object horizontally. This only visibly
changes cards, images, groups, and some shapes.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">FlipVertical()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Flips the object vertically. This only visibly
changes cards, images, groups, and some shapes.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Focus()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Selects this object so that it will handle key
presses. A focused button will appear selected, and typing Enter/Return
will click it. Typed words will get entered into the currently focused
TextField.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">GetEventHandler(eventName)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>eventName</strong>:<em>string</em> - The
name of the event handler to look up.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>string</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns a string containing this object's event
handling code for the given <strong>eventName</strong></td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Hide()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Hides this object if it was visible.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">IsTouching(other)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>other</strong>:<em>object</em> - The
other object to compare to this one<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>bool</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns <strong>True</strong> if this object is
touching the <strong>other</strong> object passed into this function,
otherwise returns <strong>False</strong>.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">IsTouchingEdge(other)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>other</strong>:<em>object</em> - The
other object to compare to this one<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>list</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Returns <strong>None</strong> if this object is
not touching any edges of the <strong>other</strong> object passed into
this function. If this object is touching any edges of the other object,
the return value will be a list including one or more of the strings:
'Top', 'Bottom', 'Left', or 'Right', accordingly.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">IsTouchingPoint(point)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>point</strong>:<em>point</em> - Checks
whether this point is inside the object.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>bool</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Returns <strong>True</strong> if this object is
touching the <strong>point</strong> passed into this function, otherwise
returns <strong>False</strong>.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OrderBackward()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Moves this object one position closer to the back
of the card or group it is contained in. But note that all buttons and
text fields will remain in front of all other objects.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OrderForward()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Moves this object one position closer to the
front of the card or group it is contained in. But note that all buttons
and text fields will remain in front of all other objects.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OrderToBack()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Moves this object to the back of the card or
group it is contained in, behind all other objects. But note that all
buttons and text fields will remain in front of all other objects.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OrderToFront()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Moves this object to the front of the card or
group it is contained in, in front of all other objects. But note that
all buttons and text fields will remain in front of all other
objects.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OrderToIndex(toIndex)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>toIndex</strong>:<em>int</em> - The index
to move this object to, in the list of the card or group's children.
Index 0 is at the back.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Moves this object to the given index, in the list
of its parent's children, with 0 being at the back. But note that all
buttons and text fields will remain in front of all other objects.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">SendMessage(message)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>message</strong>:<em>string</em> - The
message being sent to this object.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Sends a <strong>message</strong> to this object,
that the object can handle in its OnMessage event code. For example, you
could send the message 'reset' to an object, and in its OnMessage code,
it could check for whether <strong>message</strong> == 'reset', and then
set some variables back to their initial values.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">SetBounceObjects(objects)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>objects</strong>:<em>list</em> - A list
of objects that this object should bounce off of<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Sets up this object so that it will automatically
bounce off of the given objects, if it intersects with an edge of any of
the objects in the list, while this object's speed is non-zero. When an
object bounces, its OnBounce() event will run.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">SetEventHandler(eventName, code)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>eventName</strong>:<em>string</em> - The
name of the event handler to set.<br />
<strong>code</strong>:<em>string</em> - The code to run on this
event.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Sets this object's event handling code for the
given <strong>eventName</strong> to<strong>code</strong>.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Show()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Shows this object if it was not visible.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">StopAnimating(propertyName)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>propertyName</strong>:<em>string</em> -
optional name of the property to stop animating, for example: "size" or
"position". If left blank, stops all animations of properties of this
object.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Stops the animation specified by
<strong>propertyName</strong> from running on this object, or if no
<strong>propertyName</strong> is specified, stops all running animations
on this object. Any animated properties are left at their current,
mid-animation values.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">StopHandlingMouseEvent()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">If you call this method from your event code for
any OnMouseDown(), OnMouseMove(), or OnMouseUp() event, CardStock will
skip running code for this event for any overlapping objects underneath
this object, which would otherwise be run immediately after this
object's event code finishes. Calling this method from any non-mouse
event code does nothing. Should be run as
self.StopHandlingMouseEvent().</td>
</tr>
</tbody>
</table>

  
  
<span id="#object.events"></span>

### Events

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Event</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnBounce(otherObject, edge):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>otherObject</strong>:<em>object</em> -
The other object that this object just bounced off of.<br />
<strong>edge</strong>:<em>string</em> - The edge of the other object
that we just bounced off of ('Left', 'Right', 'Top', or 'Bottom').<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnBounce</strong> event is run
whenever this object collides with an object that it knows to bounce off
of. Set up the list of objects that this object will bounce off of by
calling object.SetBounceObjects(list) with that list of objects. For
example, if you have called ball.SetBounceObjects([card]), then the ball
object will bounce off of the edges of the card. And when the ball
touches the top of the card, ball.speed.y will flip from positive to
negative, so that the ball will start moving downwards, and the
<strong>OnBounce(otherObject, edge)</strong> event will run with
otherObject=card and edge='Top'.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OnMessage(message):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>message</strong>:<em>string</em> - This
is the message string that was passed into a SendMessage() or
BroadcastMessage() call.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">The <strong>OnMessage</strong> event is run when
BroadcastMessage() is called, or SendMessage() is called on this object.
The <strong>message</strong> string passed into SendMessage() or
BroadcastMessage() is delivered here.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnMouseDown(mousePos):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>mousePos</strong>:<em>point</em> - This
is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnMouseDown</strong> event is run
when the mouse button gets clicked down inside of this object, and gives
you the current mouse position as the point <strong>mousePos</strong>.
This event will be run for all objects underneath the mouse pointer,
from the topmost object, down to the card itself, unless this
propagation is stopped by calling self.StopHandlingMouseEvent() from
your code.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OnMouseEnter(mousePos):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>mousePos</strong>:<em>point</em> - This
is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">The <strong>OnMouseEnter</strong> event is run
when the mouse pointer moves onto this object.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnMouseExit(mousePos):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>mousePos</strong>:<em>point</em> - This
is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnMouseExit</strong> event is run
when the mouse pointer moves back off of this object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OnMouseMove(mousePos):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>mousePos</strong>:<em>point</em> - This
is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">The <strong>OnMouseMove</strong> event is run
every time the mouse moves, while over this object, whether or not the
mouse button is down, and gives you the current mouse position as the
point <strong>mousePos</strong>. This event will be run for all objects
underneath the mouse pointer, from the topmost object, down to the card
itself, unless this propagation is stopped by calling
self.StopHandlingMouseEvent() from your code.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnMouseUp(mousePos):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>mousePos</strong>:<em>point</em> - This
is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnMouseUp</strong> event is run when
the mouse button is released over this object, and gives you the current
mouse position as the point <strong>mousePos</strong>. This event will
be run for all objects underneath the mouse pointer, from the topmost
object, down to the card itself, unless this propagation is stopped by
calling self.StopHandlingMouseEvent() from your code.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OnPeriodic(elapsedTime):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>elapsedTime</strong>:<em>float</em> -
This is the number of seconds since the last time this event was run,
normally about 0.03.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">The <strong>OnPeriodic</strong> event is run
approximately 30 times per second on every object on the current page,
and gives your object a chance to run periodic checks, for example
checking for collisions using IsTouching().</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnSetup():</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnSetup</strong> event is run once
for every object in your stack, immediately when the stack starts
running, before showing the first card. This is a great place to run any
imports that your program needs, and to define functions, and set up any
variables with their initial values.</td>
</tr>
</tbody>
</table>

  
  

------------------------------------------------------------------------

<span id="#stack"></span>

## Stack

The stack object represents your whole CardStock program. You can always
access the stack as the global variable **stack**. And you can access
any of the stack's cards as stack.cardName.

  
  
<span id="#stack.props"></span>

### Properties

| Property    | Type     | Description                                                                                                                   |
|:------------|:---------|:------------------------------------------------------------------------------------------------------------------------------|
| currentCard | *object* | This is the card object that is currently visible. stack.**currentCard**.number will give you the number of the current card. |
| numCards    | *int*    | This is the number of cards in this stack. You can read this value, but not set it.                                           |

  
  
<span id="#stack.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AddCard(name, atNumber)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>name</strong>:<em>string</em> - an
optional argument giving the name to use for this new card object. If
omitted, the name will be 'card_{N}'.<br />
<strong>atNumber</strong>:<em>int</em> - an optional argument giving the
card number in the stack where the card should be added. Number 1 is at
the beginning. If omitted, the card will be added at the end of the
stack.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>card</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Adds a new empty card to the stack, and returns
the card object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">CardWithNumber(number)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>number</strong>:<em>int</em> - the card
number of the card to get.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>card</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Returns the card at card <strong>number</strong>.
The first card is <strong>number</strong> 1.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">GetSetupValue()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">If this stack was started by another stack
calling RunStack() with a setupValue argument, you can call this
<strong>GetSetupValue()</strong> method to get the setupValue that was
passed in from the calling stack. Otherwise this will return None.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Return(returnValue)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>returnValue</strong>:<em>any</em> - An
optional value to pass back to the previous stack, that we are returning
to.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">If this stack was started from within another
stack, by calling <strong>RunStack()</strong>, this function will
immediately stop the current event without returning, exit this stack,
and return to the previous stack. If you include a
<strong>returnValue</strong>, this value will be returned by the calling
stack's <strong>RunStack()</strong> call, which will now finally return.
If the current stack was not started by a <strong>RunStack()</strong>
call, this function does nothing, and returns normally.</td>
</tr>
</tbody>
</table>

  
  
<span id="#stack.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#card"></span>

## Card

Cards are the pages of your stack. Each card has its own set of objects,
andits own code for handling events. The below properties, methods, and
events, in addition to those in the All Objects section, apply to card
objects. Access an object's properties or methods as, for example,
objectName.size or objectName.Focus(). You can also access a child
object of this card as card.objectName.

  
  
<span id="#card.props"></span>

### Properties

| Property  | Type     | Description                                                                                                                                                             |
|:----------|:---------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| canResize | *bool*   | If **canResize** is **True**, the user can resize the stack window while running it. If it's **False**, the user can't resize the window while the stack runs.          |
| canSave   | *bool*   | If **canSave** is **True**, the user can save the stack while running it. If it's **False**, the user can't save, so the stack will always start out in the same state. |
| fillColor | *string* | The fillColor is used to fill in the background of this card. This can be a color word like white, or an HTML color like \#EEEEEE for a light grey.                     |
| number    | *int*    | This is the card number of this card. The first card is **number** 1. You can read this value, but not set it.                                                          |

  
  
<span id="#card.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AddButton(name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>name</strong>:<em>string</em> - an
optional argument giving the name to use for this new Button object. If
omitted, the name will be 'button_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>button</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Adds a new Button to the card, and returns the
new object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AddGroup(objects, name)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>objects</strong>:<em>list</em> - a list
of object, all on the same card, to include in the new group
object.<br />
<strong>name</strong>:<em>string</em> - an optional argument giving the
name to use for this new Group object. If omitted, the name will be
'group_{N}'.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>group</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Adds a new Group to the card, and returns the new
object.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AddImage(name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>name</strong>:<em>string</em> - an
optional argument giving the name to use for this new Image object. If
omitted, the name will be 'image_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>image</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Adds a new Image to the card, and returns the new
object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AddLine(points, name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>points</strong>:<em>list</em> - a list of
points, that are the locations of each vertex along the line, relative
to the bottom-left corner of the card. It can hold just two points to
create a simple line segment, or more to create a more complex
multi-segment line.<br />
<strong>name</strong>:<em>string</em> - an optional argument giving the
name to use for this new Line object. If omitted, the name will be
'shape_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>line</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Adds a new Line to the card, and returns the new
object.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AddOval(name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>name</strong>:<em>string</em> - an
optional argument giving the name to use for this new Oval object. If
omitted, the name will be 'shape_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>oval</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Adds a new Image to the card, and returns the new
object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AddPolygon(points, name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>points</strong>:<em>list</em> - a list of
points, that are the locations of each vertex along the outline of the
polygon, relative to the bottom-left corner of the card. It must hold
three or more points to display properly as a polygon.<br />
<strong>name</strong>:<em>string</em> - an optional argument giving the
name to use for this new Line object. If omitted, the name will be
'shape_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>poly</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Adds a new Polygon shape to the card, and returns
the new object.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AddRectangle(name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>name</strong>:<em>string</em> - an
optional argument giving the name to use for this new Rectangle object.
If omitted, the name will be 'shape_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>rect</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Adds a new Rectangle to the card, and returns the
new object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AddRoundRectangle(name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>name</strong>:<em>string</em> - an
optional argument giving the name to use for this new Round Rectangle
object. If omitted, the name will be 'shape_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>roundrect</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Adds a new Round Rectangle to the card, and
returns the new object.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AddTextField(name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>name</strong>:<em>string</em> - an
optional argument giving the name to use for this new Text Field object.
If omitted, the name will be 'field_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>textfield</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Adds a new Text Field to the card, and returns
the new object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AddTextLabel(name, ...)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>name</strong>:<em>string</em> - an
optional argument giving the name to use for this new Text Label object.
If omitted, the name will be 'label_{N}'.<br />
<strong>...</strong> - optionally set more properties here. For example,
include position=(10,10)<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em>textlabel</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Adds a new Text Label to the card, and returns
the new object.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimateFillColor(duration, endColor,
onFinished)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endColor</strong>:<em>string</em> - the final fillColor at the
end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates this card's
<strong>fillColor</strong> to <strong>endColor</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">StopAllAnimating(propertyName)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>propertyName</strong>:<em>string</em> -
optional name of the property to stop animating, for example: "size" or
"position". If left blank, stops animations of all properties of this
card and its children.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Stops the animation specified by
<strong>propertyName</strong> from running on this card and on all
objects on this card, or if no <strong>propertyName</strong> is
specified, stops all running animations on this card and on all objects
on this card. Any animated properties are left at their current,
mid-animation values.</td>
</tr>
</tbody>
</table>

  
  
<span id="#card.events"></span>

### Events

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Event</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnExitStack():</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnExitStack</strong> event is run for
all cards when the stack exits, whether from the File Close menu item,
the Quit() function, the stack.Return() method,or closing the stack
viewer window. You can use this to clean up any external resources --
for example, closing files. This event needs to run quickly, so it's not
able to call functions like Alert(), AskText(), AskYesNo(), RunStack(),
etc.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OnHideCard():</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">The <strong>OnHideCard</strong> event is run when
a card is hidden, right before the new card's OnShowCard event is run,
when going to another card.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnKeyDown(keyName):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>keyName</strong>:<em>string</em> - The
name of the pressed key<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnKeyDown</strong> event is run any
time a keyboard key is pressed down. Regular keys are named as capital
letters and digits, like 'A' or '1', and other keys have keyNames like
'Shift', 'Return', 'Escape', 'Left', and 'Right'.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OnKeyHold(keyName, elapsedTime):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>keyName</strong>:<em>string</em> - The
name of the key that is still being held down<br />
<strong>elapsedTime</strong>:<em>float</em> - This is the number of
seconds since the key press started, or since the last time this event
was run, normally about 0.03.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">The <strong>OnKeyHold</strong> event is run
repeatedly, while any keyboard key is pressed down. Regular keys are
named as capital letters and digits, like 'A' or '1', and other keys
have keyNames like 'Shift', 'Return', 'Escape', 'Left', and
'Right'.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnKeyUp(keyName):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>keyName</strong>:<em>string</em> - The
name of the released key<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnKeyUp</strong> event is run any
time a pressed keyboard key is released. Regular keys are named as
capital letters and digits, like 'A' or '1', and other keys have
keyNames like 'Shift', 'Return', 'Escape', 'Left', and 'Right'.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OnResize():</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">The <strong>OnResize</strong> event is run on the
currently visible card when the stack window is resized.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnShowCard():</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnShowCard</strong> event is run any
time a card is shown, including when the first card is initially shown
when the stack starts running.</td>
</tr>
</tbody>
</table>

  
  

------------------------------------------------------------------------

<span id="#button"></span>

## Button

Buttons show their title, and when clicked, run their OnClicked event
code. The below properties, methods, and events, in addition to those in
the All Objects section, apply to button objects. Access an object's
properties or methods as, for example, objectName.size or
objectName.Focus()

  
  
<span id="#button.props"></span>

### Properties

| Property  | Type     | Description                                                                                                                                                                              |
|:----------|:---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| hasBorder | *bool*   | By default buttons show a rectangular or rounded border, depending on your computer's operating system. But you can disable this border, so the button is clear, just showing its title. |
| title     | *string* | The **title** property is the visible text on the button.                                                                                                                                |

  
  
<span id="#button.methods"></span>

### Methods

| Method  | Arguments | Return | Description                            |
|:--------|:----------|:-------|:---------------------------------------|
| Click() |           |        | Runs this button's OnClick event code. |

  
  
<span id="#button.events"></span>

### Events

| Event      | Arguments | Description                                                                                                                                                                                                                                                       |
|:-----------|:----------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| OnClick(): |           | The **OnClick** event is run when a user clicks down on this button, and releases the mouse, while still inside the button. It is also run when the button's Click() method is called, or when the user pressed the Enter/Return key while the button is focused. |

  
  

------------------------------------------------------------------------

<span id="#textfield"></span>

## Text Field

Text fields are object where your stack's users can enter or edit text.
The below properties, methods, and events, in addition to those in the
All Objects section, apply to text field objects. Access an object's
properties or methods as, for example, objectName.size or
objectName.Focus()

  
  
<span id="#textfield.props"></span>

### Properties

| Property     | Type                                   | Description                                                                                                                                                                                                                                                                                                      |
|:-------------|:---------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| alignment    | *\[Left, Center, Right\]*              | By default, text fields start aligned to the left, but you can change this property to make your text centered, or aligned to the right.                                                                                                                                                                         |
| font         | *\[Default, Serif, Sans-Serif, Mono\]* | The **font** used for the text in this field.                                                                                                                                                                                                                                                                    |
| fontSize     | *int*                                  | The point size for the font used for the text in this field.                                                                                                                                                                                                                                                     |
| isEditable   | *bool*                                 | By default text fields can be edited by the user. But you can set this to **False** so that the text can not be edited.                                                                                                                                                                                          |
| isMultiline  | *bool*                                 | By default, text fields hold only one line of text. But you can set the **isMultiline** property to **True** to let them hold multiple lines of text.                                                                                                                                                            |
| selectedText | *string*                               | A text field's **selectedText** value is the string that is currently selected within the field's text. For example, if the text is 'Hello', and the 'He' is selected, then the **selectedText** value would be 'He'.                                                                                            |
| selection    | *list*                                 | A text field's **selection** value is a list of 2 numbers. The first is the start position of the selection within the field's text, and the second is the position of the end of the selection. For example, if the text is 'Hello', and the 'He' is selected, then the value of **selection** would be (0, 2). |
| text         | *string*                               | The **text** property holds the contents of this field as a string.                                                                                                                                                                                                                                              |
| textColor    | *string*                               | The color used for the text in this field. This can be a color word like red, or an HTML color like \#333333 for dark gray.                                                                                                                                                                                      |

  
  
<span id="#textfield.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimateTextColor(duration, endColor, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endColor</strong>:<em>string</em> - the final textColor at the
end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates fading this object's
<strong>textColor</strong> to <strong>endColor</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Enter()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Runs this text field's OnTextEnter event
code.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">SelectAll()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Selects all text in this text field.</td>
</tr>
</tbody>
</table>

  
  
<span id="#textfield.events"></span>

### Events

| Event            | Arguments | Description                                                                                             |
|:-----------------|:----------|:--------------------------------------------------------------------------------------------------------|
| OnTextChanged(): |           | The **OnTextChanged** event is run every time the user makes any change to the text in this text field. |
| OnTextEnter():   |           | The **OnTextEnter** event is run when the user types the Enter key in this text field.                  |

  
  

------------------------------------------------------------------------

<span id="#textlabel"></span>

## Text Label

Text labels are objects that show text on the card, but are not editable
by users. The below properties, methods, and events, in addition to
those in the All Objects section, apply to text label objects. Access an
object's properties or methods as, for example, objectName.size or
objectName.Focus()

  
  
<span id="#textlabel.props"></span>

### Properties

| Property      | Type                                   | Description                                                                                                                                                 |
|:--------------|:---------------------------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------|
| alignment     | *\[Left, Center, Right\]*              | By default text fields start aligned to the left, but you can change this property to make your text centered, or aligned to the right.                     |
| canAutoShrink | *bool*                                 | When the **canAutoShrink** property is True, the **fontSize** of the text in this label will shrink if needed, to fit into the label object's current size. |
| font          | *\[Default, Serif, Sans-Serif, Mono\]* | The **font** used for the text in this label.                                                                                                               |
| fontSize      | *int*                                  | The point size for the font used for the text in this label.                                                                                                |
| text          | *string*                               | The **text** property is the text contents of this label.                                                                                                   |
| textColor     | *string*                               | The color used for the text in this label. This can be a color word like red, or an HTML color like \#333333 for dark gray.                                 |

  
  
<span id="#textlabel.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimateTextColor(duration, endColor, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endColor</strong>:<em>string</em> - the final textColor at the
end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates fading this object's
<strong>textColor</strong> to <strong>endColor</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#textlabel.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#webview"></span>

## Web View

Web views are objects that let you load web pages into your stacks. The
below properties, methods, and events, in addition to those in the All
Objects section, apply to web view objects. Access an object's
properties or methods as, for example, objectName.size or
objectName.Focus()

  
  
<span id="#webview.props"></span>

### Properties

| Property     | Type     | Description                                                                                                                                                                                                                                                                                                                               |
|:-------------|:---------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| HTML         | *string* | This is the current HTML content of the webview.                                                                                                                                                                                                                                                                                          |
| URL          | *string* | This is the current URL being shown by the Web View. Set this property to go to a web page.                                                                                                                                                                                                                                               |
| allowedHosts | *list*   | If the **allowedHosts** list is empty, then this WebView will be allowed to load any URL. If this list contains hostnames like 'google.com', then the WebView will only be allowed to load URLs from these web hosts, and attempts to load other URLs, either by setting the **URL** property directly, or by clicking a link, will fail. |
| canGoBack    | *bool*   | This is True if the webview has pages in its history to go back to, otherwise it is False. This value can be read but not set.                                                                                                                                                                                                            |
| canGoForward | *bool*   | This is True if the webview has gone back, and has history pages available to go forward to, otherwise it is False. This value can be read but not set.                                                                                                                                                                                   |

  
  
<span id="#webview.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">GoBack()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Make the WebView go back through its history
list.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">GoForward()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Make the WebView go forward through its history
list.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">RunJavaScript(code)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>code</strong>:<em>string</em> - The
JavaScript code to run in this Web View<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em>string</em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Runs the given JavaScript <strong>code</strong>
and returns any result.</td>
</tr>
</tbody>
</table>

  
  
<span id="#webview.events"></span>

### Events

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 33%" />
<col style="width: 33%" />
<col style="width: 33%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Event</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">OnCardStockLink(message):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>message</strong>:<em>string</em> - This
is the message part of a 'cardstock:message' URL.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">The <strong>OnCardStockLink</strong> event is run
whenever a web page tries to load a URL of the form cardstock:message.
You can add code in this event to respond to actions in a web page that
call a cardstock: URL.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">OnDoneLoading(URL, didLoad):</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>URL</strong>:<em>string</em> - This is
the URL of the web page that just loaded.<br />
<strong>didLoad</strong>:<em>bool</em> - True if the URL loaded
successfully, otherwise False.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">The <strong>OnDoneLoading</strong> event is run
whenever a web page finishes loading.</td>
</tr>
</tbody>
</table>

  
  

------------------------------------------------------------------------

<span id="#image"></span>

## Image

Image objects show an image from an image file. The below properties,
methods, and events, in addition to those in the All Objects section,
apply to image objects. Access an object's properties or methods as, for
example, objectName.size or objectName.Focus()

  
  
<span id="#image.props"></span>

### Properties

| Property | Type                                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|:---------|:-------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| file     | *string*                             | The file path of the image file to display in this image object.                                                                                                                                                                                                                                                                                                                                                                                                                            |
| fit      | *\[Center, Stretch, Contain, Fill\]* | This property controls how the image is resized to fit into the image object. Center shows the image full size, centered in the image object, and clipped at the image object border. Stretch resizes and stretches the image to fit exactly into the image object. Contain sizes the image to fit inside the image object, while keeping the original image aspect ratio. Fill sizes the image to just barely fill the entire image object, while keeping the original image aspect ratio. |

  
  
<span id="#image.methods"></span>

### Methods

No additional methods for this object type.

  
  
<span id="#image.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#line"></span>

## Shape - Line and Pen

A line shape is a straight line connecting two points. A pen shape is
whatever shape you draw out with the pen tool. Both have a penColor and
a penThickness. The below properties and methods, in addition to
everything in the All Objects section, apply to these shape objects.

  
  
<span id="#line.props"></span>

### Properties

| Property     | Type     | Description                                                                                                                         |
|:-------------|:---------|:------------------------------------------------------------------------------------------------------------------------------------|
| penColor     | *string* | The color used for the line or shape border. This can be a color word like red, or an HTML color like \#FF0000 for pure red.        |
| penThickness | *int*    | The thickness of the line or shape border in pixels.                                                                                |
| points       | *list*   | This is the list of points that define this line, pen, or polygon object. The other shape types do not provide access to this list. |

  
  
<span id="#line.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimatePenColor(duration, endColor, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endColor</strong>:<em>string</em> - the final pen color at the
end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates fading this object's
<strong>penColor</strong> to <strong>endColor</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AnimatePenThickness(duration, endThickness,
onFinished, *args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endThickness</strong>:<em>int</em> - the final penThickness at
the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Visually animates changing this object's
<strong>penThickness</strong> to <strong>endThickness</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#line.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#shape"></span>

## Shape - Oval, Rectangle, and Polygon

Oval rectangle, and polygon shapes have a penColor and penThickness like
Line and Pen objects, but also have a fillColor. The below properties,
methods, and events, in addition to those in the All Objects section,
apply to these shape objects.

  
  
<span id="#shape.props"></span>

### Properties

| Property     | Type     | Description                                                                                                                          |
|:-------------|:---------|:-------------------------------------------------------------------------------------------------------------------------------------|
| fillColor    | *string* | The color used to fill the inside area of the shape. This can be a color word like red, or an HTML color like \#FF0000 for pure red. |
| penColor     | *string* | The color used for the line or shape border. This can be a color word like red, or an HTML color like \#FF0000 for pure red.         |
| penThickness | *int*    | The thickness of the line or shape border in pixels.                                                                                 |
| points       | *list*   | This is the list of points that define this line, pen, or polygon object. The other shape types do not provide access to this list.  |

  
  
<span id="#shape.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimateFillColor(duration, endColor, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endColor</strong>:<em>string</em> - the final fillColor at the
end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates fading this object's
<strong>fillColor</strong> to <strong>endColor</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AnimatePenColor(duration, endColor, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endColor</strong>:<em>string</em> - the final pen color at the
end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Visually animates fading this object's
<strong>penColor</strong> to <strong>endColor</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimatePenThickness(duration, endThickness,
onFinished, *args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endThickness</strong>:<em>int</em> - the final penThickness at
the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates changing this object's
<strong>penThickness</strong> to <strong>endThickness</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#shape.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#roundrect"></span>

## Shape - Round Rectangle

A round rectangle shape has a Rectangle shape's properties, and
additionally has a cornerRadius. The below properties and methods, in
addition to everything in the All Objects section, apply to these shape
objects.

  
  
<span id="#roundrect.props"></span>

### Properties

| Property     | Type     | Description                                                                                                                          |
|:-------------|:---------|:-------------------------------------------------------------------------------------------------------------------------------------|
| cornerRadius | *int*    | The radius used to draw this round rectangle's rounded corners.                                                                      |
| fillColor    | *string* | The color used to fill the inside area of the shape. This can be a color word like red, or an HTML color like \#FF0000 for pure red. |
| penColor     | *string* | The color used for the line or shape border. This can be a color word like red, or an HTML color like \#FF0000 for pure red.         |
| penThickness | *int*    | The thickness of the line or shape border in pixels.                                                                                 |
| points       | *list*   | This is the list of points that define this line, pen, or polygon object. The other shape types do not provide access to this list.  |

  
  
<span id="#roundrect.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimateCornerRadius(duration, endCornerRadius,
onFinished, *args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endCornerRadius</strong>:<em>int</em> - the final cornerRadius
at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates changing this round rectangle's
<strong>cornerRadius</strong> to <strong>endCornerRadius</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AnimateFillColor(duration, endColor, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endColor</strong>:<em>string</em> - the final fillColor at the
end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Visually animates fading this object's
<strong>fillColor</strong> to <strong>endColor</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">AnimatePenColor(duration, endColor, onFinished,
*args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endColor</strong>:<em>string</em> - the final pen color at the
end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Visually animates fading this object's
<strong>penColor</strong> to <strong>endColor</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">AnimatePenThickness(duration, endThickness,
onFinished, *args)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time
in seconds for the animation to run<br />
<strong>endThickness</strong>:<em>int</em> - the final penThickness at
the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to
run when the animation finishes.<br />
<strong>*args</strong>:<em>any</em> - 0 or more arguments and/or keyword
argumentss to pass into <strong>onFinished</strong>.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Visually animates changing this object's
<strong>penThickness</strong> to <strong>endThickness</strong>, over
<strong>duration</strong> seconds. When the animation completes, runs
the <strong>onFinished</strong> function, if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#roundrect.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#group"></span>

## Group

A group object is created when you group other objects together. It can
then be moved, resized, and rotated like other objects, and can contain
code to handle the all-objects events, but beware that ungrouping a
group destroys any code in the group object itself. (But all code in the
objects inside the group remains intact.) Group objects don't have their
own specific properties or events, but respond to the following methods,
along with everything in the All Objects section. Access an object's
properties or methods as, for example, objectName.size or
objectName.Focus(). You can also access a child object of this group as
groupName.objectName

  
  
<span id="#group.props"></span>

### Properties

No additional properties for this object type.

  
  
<span id="#group.methods"></span>

### Methods

<table data-border="0" data-cellpadding="5" data-cellspacing="0">
<colgroup>
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
<col style="width: 25%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;" data-valign="top">Method</th>
<th style="text-align: left;" data-valign="top">Arguments</th>
<th style="text-align: left;" data-valign="top">Return</th>
<th style="text-align: left;" data-valign="top">Description</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">StopAllAnimating(propertyName)</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><strong>propertyName</strong>:<em>string</em> -
optional name of the property to stop animating, for example: "size" or
"position". If left blank, stops all animations of properties of this
group and its children.<br />
</td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#CCCCCC">Stops the animation specified by
<strong>propertyName</strong> from running on this group and on all
objects in this group, or if no <strong>propertyName</strong> is
specified, stops all running animations on this group and on all objects
in this group. Any animated properties are left at their current,
mid-animation values.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Ungroup()</th>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top"
data-bgcolor="#D0DFEE">Ungroups this group. Removes the group object
from the card, and adds all of its children back onto the card as
individual objects.</td>
</tr>
</tbody>
</table>

  
  
<span id="#group.events"></span>

### Events

No additional events for this object type.
