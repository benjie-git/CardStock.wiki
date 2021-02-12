
# CardStock Reference

Below is a full listing of the CardStock-specific variables, functions,
objects, methods and events available to you in your CardStock code.
Additionally, you can import other python packages and use them however
you'd like, to make network connections, control other software or
hardware, or perform other calculations. For more information on how to
use CardStock, see the CardStock Help documentation in the Help menu.


## Data Types Used in CardStock

These are the data types used by the properties, functions, and events
in CardStock.

| Type     | Description                                                                                                                                                                                                                                    |
|:---------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| *bool*   | A bool or boolean value holds a simple True or False                                                                                                                                                                                           |
| *int*    | An int or integer value holds any whole number, positive or negative                                                                                                                                                                           |
| *float*  | A float or floating point value holds any number, including with a decimal point                                                                                                                                                               |
| *string* | A string value holds text                                                                                                                                                                                                                      |
| *object* | An object value holds a CardStock object, like a button, card, or oval                                                                                                                                                                         |
| *list*   | A list value is a container that holds a list of other values.                                                                                                                                                                                 |
| *point*  | A point value is like a list of two numbers, x and y, that describes a location in the card. For a point variable p, you can access the x value as p\[0\] or p.x, and the y value as either p\[1\] or p.y.                                     |
| *size*   | A size value is like a list of two numbers, width and height, that describes the size of an object in the card. For a size variable s, you can access the width value as s\[0\] or s.width, and the height value as either s\[1\] or s.height. |

  
  

------------------------------------------------------------------------

<span id="#globalVars"></span>

## Global Variables

Global variables are objects that are available in all of your event
code.

| Variable | Type     | Description                                                                                                                                       |
|:---------|:---------|:--------------------------------------------------------------------------------------------------------------------------------------------------|
| self     | *object* | In any object's event code, **self** always refers to the object that contains this code.                                                         |
| stack    | *object* | The **stack** is the object that represents your whole program. You can access cards in this stack as stack.cardName.                             |
| card     | *object* | The **card** is the object that represents the currently loaded card in your stack. You can access child objects of this card as card.objectName. |

  
  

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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Wait</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - Number of seconds to delay.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Delays the program from running for <strong>duration</strong> seconds. No movements or animations will happen during this time.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">RunAfterDelay</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - Number of seconds to delay.<br />
<strong>func</strong>:<em>function</em> - A function to call after the delay.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">This function lets your program continue running while a timer waits for <strong>duration</strong> seconds, and then runs the functions <strong>func</strong>. Movements, animations, and user interaction will all continue during this time.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Time</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em>float</em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Returns the time in seconds since 'The Unix Epoch', midnight UTC on January 1st, 1970. That date doesn't usually matter, since most often, you'll store the time at one point in your program, and then compare it to the new time somewhere else, to determine the difference.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Paste</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em>list</em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Pastes any CardStock objects in the clipboard from previous Copy or Cut commands, and returns a list of these pasted objects.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Alert</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>title</strong>:<em>string</em> - Text to show in the Alert dialog.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Shows an alert dialog to the user, with the <strong>title</strong> you provide, and offers an OK button.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Ask</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>title</strong>:<em>string</em> - Text to show in the Alert dialog.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em>bool</em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Shows an alert dialog to the user, with the <strong>title</strong> you provide, and offers Yes and No buttons. Returns True if Yes is clicked, and False if No is clicked.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">GotoCard</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>cardName</strong>:<em>string</em> - The name of the card to go to.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Goes to the card with the name passed in as <strong>cardName</strong>. This sends the OnHideCard event for the current card, and then the OnShowCard event for the new card, or does nothing if there is no card with that name.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">GotoCardIndex</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>cardIndex</strong>:<em>int</em> - The number of the card to go to, with 0 meaning the first card.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Goes to the card with the index passed in as <strong>cardIndex</strong>. This sends the OnHideCard event for the current card, and then the OnShowCard event for the new card, or does nothing if the index is less than 0, or larger than the number of cards-1.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">GotoNextCard</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Goes to the next card in the stack. If we're already on the last card, then loop back to the first card. This sends the OnHideCard event for the current card, and then the OnShowCard event for the new card.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">GotoPreviousCard</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Goes to the previous card in the stack. If we're already on the first card, then loop back to the last card. This sends the OnHideCard event for the current card, and then the OnShowCard event for the new card.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">PlaySound</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>file</strong>:<em>string</em> - This is the filename of the .wav format audio file to play, relative to where the stack file lives.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Starts playing the .wav formatted sound file at location <strong>file</strong>.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">StopSound</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Stops all currently playing sounds.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">BroadcastMessage</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>message</strong>:<em>string</em> - This is the message to send to all objects on this card, including the card itself.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Sends the <strong>message</strong> to this card, and all objects on this card, causing each of their OnMessage events to run with this <strong>message</strong>.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">IsKeyPressed</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>keyName</strong>:<em>string</em> - The name of the key to check.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em>bool</em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Returns <strong>True</strong> if the named keyboard key is currently pressed down, otherwise returns <strong>False</strong>.</td>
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

| Property | Type     | Description                                                                                                                                                                                                                                                                                                                                                   |
|:---------|:---------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name     | *string* | Every object has a **name** property. These are forced to be unique within each card, since these become the names of your object variables that you access from your code. An object's name can be checked, but can not be set by your code.                                                                                                                 |
| type     | *string* | Every object has a **type** property. It will be one of 'button', 'textfield', 'textlabel', 'image', 'line', 'oval', 'rect, 'round\_rect', 'stack', 'card', 'group'.                                                                                                                                                                                          |
| position | *point*  | The **position** property is a point object that describes where on the card this object's top-left corner is'. The first number, **x**, is how many pixels the object is from the left edge of the card. The second number, **y**, is how far down from the top. All objects except for cards and the stack have a position.                                 |
| size     | *size*   | The **size** property is a size object that describes how big this object is on screen. The first number, **width**, is how wide the object is, and the second number, **height**, is how tall.                                                                                                                                                               |
| center   | *point*  | The **center** property is a point object that describes where on the card this object's center is'. The first number, **x**, is how many pixels the object's center is from the left edge of the card. The second number, **y**, is how far down from the top. This value is not stored, but computed based on position and size. All objects have a center. |
| speed    | *point*  | This is the currently set speed of the object, in pixels/second in both the **x** and **y** directions.                                                                                                                                                                                                                                                       |
| visible  | *bool*   | **True** if this object is **visible**, or **False** if it is hidden.                                                                                                                                                                                                                                                                                         |
| hasFocus | *bool*   | **True** if this object is focused (if it is selected for typing), otherwise **False**. This value is not settable, but you can call the method Focus() to try to focus this object.                                                                                                                                                                          |
| parent   | *string* | **parent** is the object that contains this object. For most objects, it is the card, unless this object has been grouped, in which case its **parent** is the group object A card's **parent** is the stack. The stack has no **parent**, so stack.parent is **None**.                                                                                       |
| children | *list*   | **children** is the list of objects that this object contains. A stack has children that are cards. A card and a group can both have children objects. Other objects have no children.                                                                                                                                                                        |

  
  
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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Copy</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Copies this object onto the clipboard, same as the Edit Menu Copy command.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Cut</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Copies this object onto the clipboard and then deletes it, same as the Edit Menu Cut command.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Clone</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em>object</em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Duplicates this object, and updates the new object's name to be unique, and then returns the new object for you to store into a variable.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Delete</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Deletes this object. Like Cut, but the object does not get copied to the clipboard.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">SendMessage</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>message</strong>:<em>string</em> - The message being sent to this object.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Sends a <strong>message</strong> to this object, that the object can handle in its OnMessage event code. For example, you could send the message 'reset' to an object, and in its OnMessage code, it could check for whether <strong>message</strong> == 'reset', and then set some variables back to their initial values.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Focus</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Selects this object so that it will handle key presses. A focused button will appear selected. Typed words will get entered into the currently focused TextField.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Show</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Shows this object if it was not visible.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Hide</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Hides this object if it was visible.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">IsTouching</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>other</strong>:<em>object</em> - The other object to compare to this one<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em>bool</em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Returns <strong>True</strong> if this object is touching the <strong>other</strong> object passed into this function, otherwise returns <strong>False</strong>.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">IsTouchingEdge</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>other</strong>:<em>object</em> - The other object to compare to this one<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em>string</em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Returns <strong>None</strong> if this object is not touching any edges of the <strong>other</strong> object passed into this function. If this object is touching any edges of the other object, the return value will be 'Top', 'Bottom', 'Left', or 'Right', accordingly.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimatePosition</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endPosition</strong>:<em>point</em> - the destination top-left corner position at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates the movement of this object from its current position to <strong>endPosition</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">AnimateCenter</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endPosition</strong>:<em>point</em> - the destination center position at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Visually animates the movement of this object from its current position to have its center at <strong>endCenter</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimateSize</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endSize</strong>:<em>size</em> - the final size of this object at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates the resizing of this object from its current size to <strong>endSize</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">OnSetup():</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">The <strong>OnSetup</strong> event is run once for every object in your stack immediately when the stack is run, before loading the first card. This is a great place to run any imports that your program needs, and to define functions, and set up any variables with their initial values.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">OnMouseDown(mousePos):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>mousePos</strong>:<em>point</em> - This is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">The <strong>OnMouseDown</strong> event is run when the mouse button gets clicked down inside of this object, and gives you the current mouse position as the <strong>mousePos</strong> point.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">OnMouseMove(mousePos):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>mousePos</strong>:<em>point</em> - This is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">The <strong>OnMouseMove</strong> event is run every time the mouse moves, while over this object, whether or not the mouse button is down, and gives you the current mouse position as the <strong>mousePos</strong> point.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">OnMouseUp(mousePos):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>mousePos</strong>:<em>point</em> - This is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">The <strong>OnMouseUp</strong> event is run when the mouse button is released over this object, and gives you the current mouse position as the <strong>mousePos</strong> point.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">OnMouseEnter(mousePos):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>mousePos</strong>:<em>point</em> - This is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">The <strong>OnMouseEnter</strong> event is run when the mouse pointer moves onto this object.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">OnMouseExit(mousePos):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>mousePos</strong>:<em>point</em> - This is the current position of the mouse pointer on the card.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">The <strong>OnMouseExit</strong> event is run when the mouse pointer moves back off of this object.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">OnMessage(message):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>message</strong>:<em>string</em> - This is the message string that was passed into a SendMessage() call.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">The <strong>OnMessage</strong> event is run when SendMessage() is called on this object. The <strong>message</strong> string passed into SendMessage() is delivered here.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">OnIdle(elapsedTime):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>elapsedTime</strong>:<em>float</em> - This is the number of seconds since the last time this event was run.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">The <strong>OnIdle</strong> event is run approximately 30 times per second on every object on the current page, and gives your object a chance to run periodic checks, for example checking for collisions using IsTouching().</td>
</tr>
</tbody>
</table>

  
  

------------------------------------------------------------------------

<span id="#card"></span>

## Cards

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
| bgColor   | *string* | The color used for the background of this card. This can be a color word like grey, or an HTML color like \#EEEEEE for light grey.                                      |
| index     | *int*    | This is the card number of this card. The first card has **index** 0. You can read this value, but not set it.                                                          |
| canSave   | *bool*   | If **canSave** is **True**, the user can save the stack while running it. If it's **False**, the user can't save, so the stack will always start out in the same state. |
| canResize | *bool*   | If **canResize** is **True**, the user can resize the stack window while running it. If it's **False**, the user can't resize the window while the stack runs.          |

  
  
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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimateBgColor</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endColor</strong>:<em>string</em> - the final background color at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates this card's background color to <strong>endColor</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">OnShowCard():</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">The <strong>OnShowCard</strong> event is run any time a card is shown, including when the first card is initially shown when the stack starts running.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">OnHideCard():</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">The <strong>OnHideCard</strong> event is run when a card is hidden, right before the new card's OnShowCard event is run.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">OnKeyDown(keyName):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>keyName</strong>:<em>string</em> - The name of the pressed key<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">The <strong>OnKeyDown</strong> event is run any time a keyboard key is pressed down. Regular keys are named as capital letters and digits, like 'A' or '1', and other keys have keyNames like 'Shift', 'Enter', 'Left', and 'Right'.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">OnKeyUp(keyName):</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>keyName</strong>:<em>string</em> - The name of the released key<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">The <strong>OnKeyUp</strong> event is run any time a pressed keyboard key is released. Regular keys are named as capital letters and digits, like 'A' or '1', and other keys have keyNames like 'Shift', 'Enter', 'Left', and 'Right'.</td>
</tr>
</tbody>
</table>

  
  

------------------------------------------------------------------------

<span id="#button"></span>

## Buttons

Buttons show their title, and when clicked, run their OnClicked event
code. The below properties, methods, and events, in addition to those in
the All Objects section, apply to button objects. Access an object's
properties or methods as, for example, objectName.size or
objectName.Focus()

  
  
<span id="#button.props"></span>

### Properties

| Property | Type     | Description                                                                                                                    |
|:---------|:---------|:-------------------------------------------------------------------------------------------------------------------------------|
| title    | *string* | The **title** property is the visible text on the button.                                                                      |
| border   | *bool*   | By default buttons show a rounded **border**. But you can disable this border, so the button is clear, just showing its title. |

  
  
<span id="#button.methods"></span>

### Methods

| Method  | Arguments | Return | Description                            |
|:--------|:----------|:-------|:---------------------------------------|
| DoClick |           |        | Runs this button's OnClick event code. |

  
  
<span id="#button.events"></span>

### Events

| Event      | Arguments | Description                                                                                                                                                                              |
|:-----------|:----------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| OnClick(): |           | The **OnClick** event is run when a user clicks down on this button, and releases the mouse, while still inside the button. It is also run when the button's DoClick() method is called. |

  
  

------------------------------------------------------------------------

<span id="#textfield"></span>

## Text Fields

Text fields are object where your stack's users can enter or edit text.
The below properties, methods, and events, in addition to those in the
All Objects section, apply to text field objects. Access an object's
properties or methods as, for example, objectName.size or
objectName.Focus()

  
  
<span id="#textfield.props"></span>

### Properties

| Property  | Type                            | Description                                                                                                                                  |
|:----------|:--------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------|
| text      | *string*                        | The **text** property is the text contents of this field.                                                                                    |
| alignment | *\['Left', 'Center', 'Right'\]* | By default text fields start text on the left, but you can change this property to make your text centered, or aligned to the right.         |
| editable  | *bool*                          | By default text fields can be edited by the user. But you can disable this so that the text can not be edited, by setting this to **False**. |
| multiline | *bool*                          | By default text fields hold only one line of text. But you can set them to be **multiline**.                                                 |

  
  
<span id="#textfield.methods"></span>

### Methods

| Method    | Arguments | Return | Description                                    |
|:----------|:----------|:-------|:-----------------------------------------------|
| DoEnter   |           |        | Runs this text field's OnTextEnter event code. |
| SelectAll |           |        | Selects all text in this text field.           |

  
  
<span id="#textfield.events"></span>

### Events

| Event            | Arguments | Description                                                                                             |
|:-----------------|:----------|:--------------------------------------------------------------------------------------------------------|
| OnTextChanged(): |           | The **OnTextChanged** event is run every time the user makes any change to the text in this text field. |
| OnTextEnter():   |           | The **OnTextEnter** event is run when the user types the Enter key in this text field.                  |

  
  

------------------------------------------------------------------------

<span id="#textlabel"></span>

## Text Labels

Text labels are objects that show text on the card, but are not editable
by users. The below properties, methods, and events, in addition to
those in the All Objects section, apply to text label objects. Access an
object's properties or methods as, for example, objectName.size or
objectName.Focus()

  
  
<span id="#textlabel.props"></span>

### Properties

| Property  | Type                                   | Description                                                                                                                          |
|:----------|:---------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------|
| text      | *string*                               | The **text** property is the text contents of this label.                                                                            |
| alignment | *\[Left, Center, Right\]*              | By default text fields start text on the left, but you can change this property to make your text centered, or aligned to the right. |
| textColor | *string*                               | The color used for the text in this label. This can be a color word like red, or an HTML color like \#FF0000 for pure red.           |
| font      | *\[Default, Serif, Sans-Serif, Mono\]* | The **font** used for the text in this label.                                                                                        |
| fontSize  | *int*                                  | The point size for the font used for the text in this label.                                                                         |

  
  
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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimateTextColor</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endColor</strong>:<em>string</em> - the final text color at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates fading this object's text color to <strong>endColor</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#textlabel.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#image"></span>

## Images

Image objects show an image from an image file, and can be rotated. The
below properties, methods, and events, in addition to those in the All
Objects section, apply to image objects. Access an object's properties
or methods as, for example, objectName.size or objectName.Focus()

  
  
<span id="#image.props"></span>

### Properties

| Property | Type                             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|:---------|:---------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| file     | *string*                         | The path of the image file to display in this image object.                                                                                                                                                                                                                                                                                                                                                                                                                    |
| fit      | *\[Center, Stretch, Fit, Fill\]* | This property controls how the image is resized to fit into the image object. Center shows the image full size, centered in the image object, and clipped at the image object border. Stretch sizes and stretches the image to fit exactly into the image object. Fit sizes the image to fit inside the image object, while keeping the original image aspect ratio. Fill sizes the image to just barely fill the image object, while keeping the original image aspect ratio. |
| rotation | *float*                          | This is the angle in degrees clockwise to rotate this image. 0 is upright.                                                                                                                                                                                                                                                                                                                                                                                                     |

  
  
<span id="#image.methods"></span>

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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimateRotation</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endRotation</strong>:<em>int</em> - the final rotation angle in degrees clockwise at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates changing this image's rotation angle to <strong>endRotation</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#image.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#group"></span>

## Groups

A group object is created when you group other objects together. It can
then be moved and resized like other objects, and can contain code to
handle the common events, but beware that ungrouping a group destroys
any code in the group object itself. (But all code in the objects inside
the group remains intact.) Group objects don't have their own specific
properties, methods, or events, but respond to everything in the All
Objects section. Access an object's properties or methods as, for
example, objectName.size or objectName.Focus(). You can also access a
child object of this group as groupName.objectName

  
  
<span id="#group.props"></span>

### Properties

No additional properties for this object type.

  
  
<span id="#group.methods"></span>

### Methods

No additional methods for this object type.

  
  
<span id="#group.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#line"></span>

## Shapes - Line and Pen

A line shape is a stright line connecting two points. A pen shape is
whatever shape you draw out with the pen tool. Both have a penColor and
a penThickness. The below properties, methods, and events, in addition
to those in the All Objects section, apply to these shape objects.

  
  
<span id="#line.props"></span>

### Properties

| Property     | Type     | Description                                                                                                                  |
|:-------------|:---------|:-----------------------------------------------------------------------------------------------------------------------------|
| penThickness | *int*    | The thickness of the line or shape border in pixels.                                                                         |
| penColor     | *string* | The color used for the line or shape border. This can be a color word like red, or an HTML color like \#FF0000 for pure red. |

  
  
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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimatePenThickness</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endThickness</strong>:<em>int</em> - the final pen thickness at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates changing this object's pen thickness to <strong>endThickness</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">AnimatePenColor</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endColor</strong>:<em>string</em> - the final pen color at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Visually animates fading this object's pen color to <strong>endColor</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#line.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#shape"></span>

## Shapes - Oval and Rectangle

Oval and rectangle shapes have a penColor and penThickness like Line and
Pen objects, but also have a fillColor. The below properties, methods,
and events, in addition to those in the All Objects section, apply to
these shape objects.

  
  
<span id="#shape.props"></span>

### Properties

| Property     | Type     | Description                                                                                                                          |
|:-------------|:---------|:-------------------------------------------------------------------------------------------------------------------------------------|
| fillColor    | *string* | The color used to fill the inside area of the shape. This can be a color word like red, or an HTML color like \#FF0000 for pure red. |
| penThickness | *int*    | The thickness of the line or shape border in pixels.                                                                                 |
| penColor     | *string* | The color used for the line or shape border. This can be a color word like red, or an HTML color like \#FF0000 for pure red.         |

  
  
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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimateFillColor</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endColor</strong>:<em>string</em> - the final fill color at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates fading this object's fill color to <strong>endColor</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">AnimatePenThickness</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endThickness</strong>:<em>int</em> - the final pen thickness at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Visually animates changing this object's pen thickness to <strong>endThickness</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimatePenColor</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endColor</strong>:<em>string</em> - the final pen color at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates fading this object's pen color to <strong>endColor</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#shape.events"></span>

### Events

No additional events for this object type.

  
  

------------------------------------------------------------------------

<span id="#round_rect"></span>

## Shapes - Round Rectangle

A round rectangle shape has a Rectangle shape's properties, and
additionally has a cornerRadius. The below properties, methods, and
events, in addition to those in the All Objects section, apply to round
rectangle objects.

  
  
<span id="#round_rect.props"></span>

### Properties

| Property     | Type     | Description                                                                                                                          |
|:-------------|:---------|:-------------------------------------------------------------------------------------------------------------------------------------|
| cornerRadius | *int*    | The radius used to draw this round rectangle's rounded corners.                                                                      |
| fillColor    | *string* | The color used to fill the inside area of the shape. This can be a color word like red, or an HTML color like \#FF0000 for pure red. |
| penThickness | *int*    | The thickness of the line or shape border in pixels.                                                                                 |
| penColor     | *string* | The color used for the line or shape border. This can be a color word like red, or an HTML color like \#FF0000 for pure red.         |

  
  
<span id="#round_rect.methods"></span>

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
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimateCornerRadius</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endCornerRadius</strong>:<em>int</em> - the final corner radius at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates changing this round rectangle's corner radius to <strong>endCornerRadius</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">AnimateFillColor</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endColor</strong>:<em>string</em> - the final fill color at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Visually animates fading this object's fill color to <strong>endColor</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
<tr class="odd">
<th style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">AnimatePenThickness</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endThickness</strong>:<em>int</em> - the final pen thickness at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#CCCCCC">Visually animates changing this object's pen thickness to <strong>endThickness</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
<tr class="even">
<th style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">AnimatePenColor</th>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><strong>duration</strong>:<em>float</em> - time in seconds to run the animation<br />
<strong>endColor</strong>:<em>string</em> - the final pen color at the end of the animation<br />
<strong>onFinished</strong>:<em>function</em> - an optional function to run when the animation finishes.<br />
</td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE"><em></em></td>
<td style="text-align: left;" data-valign="top" data-bgcolor="#D0DFEE">Visually animates fading this object's pen color to <strong>endColor</strong>, over <strong>duration</strong> seconds. When the animation completes, runs the <strong>onFinished</strong> function if one was passed in.</td>
</tr>
</tbody>
</table>

  
  
<span id="#round_rect.events"></span>

### Events

No additional events for this object type.

  
  
