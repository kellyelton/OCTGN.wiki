**Quick-Jump: [Global](#globalClass) | [Player](#playerClass) | [Group](#groupClass) | [Table](#tableClass) | [Pile](#pileClass) | [Card](#cardClass)**

----------

<a name="globalClass"/>
# GLOBAL CLASS
 FUNCTION | DESCRIPTION | VERSION ADDED   
----------|-------------|---------------
 [askCard()](#askcard) | Shows a dialog box so that the user can choose a card type and quantity |
 [askChoice()](#askchoice) | Shows a dialog box with multiple buttons that the user can choose from | 3.1.35 27/05/2013
 [askInteger()](#askinteger) | Creates a dialog box to input a number |
 [askMarker()](#askmarker) | Shows a dialog box so that the user can choose a marker type and quantity |
 [confirm()](#confirm) | Creates a yes/no dialog box |
 [gameVersion()](#gameversion) | Returns the game definition's current version |
 [getGlobalVariable()](#getglobalvariable) | Returns the value of a game-defined global variable |
 [getSetting()](#getsetting) | Returns a saved game setting | 3.1.56 30/07/2013
 [mute()](#mute) | Mute's OCTGN's automatic chat log notifications |
 [notify()](#notify) | Sends a notification message to all players |
 [openUrl()](#openurl) | Opens the URL in your default browser |
 [playSound()](#playsound) | Plays a pre-defined sound file |
 [remoteCall()](#remotecall) | Invokes a function remotely for a specific player | 3.1.87 08/09/2013
 [rnd()](#rnd) | Generates a random number between two integers |
 [setGlobalVariable()](#setglobalvariable) | Sets the value of a game-defined global variable |
 [setSetting()](#setsetting) | Saves a game setting | 3.1.56 30/07/2013
 [turnNumber()](#turnnumber) | Returns the internal turn count |
 [version()](#version) | Returns OCTGN's current version |
 [webRead()](#webread) | Reads the contents of a URL and the HTTP status code |
 [whisper()](#whisper) | Sends a notification message to the local player |

<a name="mute" />
## mute()

Stops OCTGN from logging its own messages to the chat log. This only applies to the context of the executed function, and does not persist between Python functions.

This function is useful if you want to use your own chat log notifications for functions such as shuffling, adding markers to cards, increasing counters, or moving cards.

<a name="notify"/>
## notify(message)

| Argument | Type    |Description |
|----------|---------|------------|
| message | string | a customized message to send to the chat log of all players. |

Sends a customized message to the chat log of all players.  You can use Python's `str.format()` method to include variables in the string.

If you pass a **Player** object as a variable, OCTGN will replace it with the player's nickname.  If you pass a **Card** object, OCTGN will replace it with the card's name, and you can 'Hover' over the name to display the card's image.

```python
notify("{} plays {} from his hand.".format(me, card))
>>> "Joe plays Ace of Spades from his hand."
```
<a name="whisper" />
## whisper(message)

| Argument | Type    |Description |
|----------|---------|------------|
| message | string | a customized message to send to the local player's chat log. |

Sends a customized message to the chat log of the local player only.  You can use Python's `str.format()` method to include variables in the string.

If you pass a **Player** object as a variable, OCTGN will replace it with the player's nickname.  If you pass a **Card** object, OCTGN will replace it with the card's name, and you can 'Hover' over the name to display the card's image.

```python
whisper("You can't play {}, {}.".format(card, me))
>>> "You can't play Blue Bunny, Dave."
```

**NOTE**: Since `whisper()` doesn't send through the server network, it sometimes appears in the chat log before notify() messages will, even if whisper() is processed first.

## rnd(min, max)

| Argument | Type    |Description |
|----------|---------|------------|
| min | integer | The lowest value that the random number can be |
| max | integer | The highest value that the random number can be |

Returns a random **INTEGER** value between *min* and *max*.

This method is generally better than Python's built-in functions because it is distributed. Other players can check that you don't cheat while choosing the number.

```python
num = rnd(3, 6)
print num
>>> 5
```

Due to `rnd()`'s distributed nature, it has become a popular work-around to several of OCTGN's bugs and issues, such as [#412](https://github.com/kellyelton/OCTGN/issues/412) and [#110](https://github.com/kellyelton/OCTGN/issues/110). It can force a delay at a specific point of a script's execution, to allow OCTGN to 'catch up' with the script execution.

<a name="webread" />
## webRead(url, timeout = 0)

| Argument | Type    |Description |
|----------|---------|------------|
| url | string | The URL of a web page |
| timeout | integer | **(OPTIONAL)** The length of time (in milliseconds) to wait before timing out.

Reads the contents of a web page

Returns a **tuple** (contents, code) where **STRING** *contents* is the contents of the web page, and **INT** *code* is the HTTP code of that page (currently supports 200, 403, 404, 500).

```python
contents, code = webRead('http://www.mysite.com/test.php', 5000)
print contents
>>> 'Welcome to my webpage!'
print code
>>> 200
```

NOTE: The intended purpose of this method is to allow python to read simple text web pages hosted online, to allow more dynamic scripting without having to force game definition updates.  There may be many other uses as well.

<a name="openurl" />
## openUrl(url)

| Argument | Type    |Description |
|----------|---------|------------|
| url | string | The URL of a web page |

Opens the user's default web browser to the URL given.  It will always ask for the user's permission first, to allow for URL verification.  Please be responsible when using this method.

```python
openUrl('http://www.octgn.net')
```

<a name="turnnumber" />
## turnNumber()

Read-only: Returns the current turn number as an **INTEGER** (from the internal turn counter).

```python
turn = turnNumber()
print turn
>>> 7
```

<a name="confirm" />
## confirm(message)

| Argument | Type    |Description |
|----------|---------|------------|
| message | string | a customized message to display in the dialog box. |

Displays a dialog window with the message, and YES/NO buttons as inputs. 

Returns **True** if the user chooses 'YES', **False** if the user chooses 'NO', and **None** if they close the window.

```python
choice = confirm("Do you want to play {}?".format(card.name))
print choice
>>> False
```

<a name="askinteger" />
## askInteger(message, defaultValue)

| Argument | Type    |Description |
|----------|---------|------------|
| message | string | a customized message to display in the dialog box. |
| defaultValue | integer | the default number to display in the input box. |

Displays a dialog box with themessage, and an input box to enter in a **POSITIVE INTEGER** value.

Returns the inputted **INTEGER**, or **None** if the user closes the window instead.

```python
count = askInteger("Draw how many cards?", 10)
if count == None: return
print count
>>> 10
```

<a name="askmarker" />
## askMarker()

Displays a dialog box with all markers defined in the game, so that the user can choose a marker and quantity.

Returns a **tuple** (guid, quantity), where **STRING** *guid* is the GUID of the chosen marker, and **INTEGER** *quantity* is the chosen quantity.  (None, 0) will be returned if the user doesn't choose a marker (closes the window).

```python
marker, qty = askMarker()
if qty == 0: return
card.markers[marker] += qty
print marker
>>> '19663776-58c4-431e-850b-70f3f05118dc'
print qty
>>> 4
```

<a name="askchoice" />
## askChoice(message, buttonList, colorList, customButton = None)

| Argument | Type    |Description |
|----------|---------|------------|
| message | string | a customized message to display in the dialog box. |
| buttonList | list | A list of **STRING** values specifying the labels of each choice button. |
| colorList | list | a list of **STRING** values specifying the color of each button's background.  The color values MUST be in the #HEX color format. |
| customButton | string | **(OPTIONAL)** A label for the custom button, which will not appear if no label is given. |

Displays a multiple-choice dialog box with a list of buttons that the user can choose from.  An optional custom confirmation button can also be defined which returns a special case.

Returns **0** if the customButton is pressed, **None** if the window is closed, else an **INTEGER** value (starting with 1) corresponding to the chosen button's placement in the window.
(NOTE that the returning integer will always be 1 greater than the index of that label in the original choice List)

```python
choiceList = ['Heart', 'Diamond', 'Spade', 'Club']
colorsList = ['#FF0000', '#FF0000', '#000000', '#000000'] 
choice = askChoice("Pick a suit:", choiceList, colorsList, customButton = "Nah I'm good")
print choice
>>> 2
```
NOTE: The colors list must be the exact same length as the choice list, as they correspond to the same indexes.  If the lengths are different, then the colors will not appear.

<a name="askcard" />
## askCard(properties, operator = "and")

| Argument | Type    |Description |
|----------|---------|------------|
| properties | dictionary | A dictionary of property:value pairs that filter the viewable cards in the window. |
| operator | string | **(OPTIONAL)** Only accepts "and" or "or", as operators for the filtered list. |

_This function is case insensitive_

Displays a dialog so that the user can choose a card type and quantity.  Cards are pulled from the card database and filtered based on property matches listed in the dictionary.

Returns a **tuple** (guid, quantity), where **STRING** *guid* is the GUID of the chosen card, and **INTEGER** *quantity* is the chosen quantity.  (None, 0) will be returned if the user doesn't choose a card (closes the window).

The *properties* parameter should follow the proper Python syntax for dictionaries, and all objects in the dictionary should be **STRING**s.  You may pass a pre-defined dictionary as a variable.  Having multiple keys in the dictionary allows filtering of multiple properties.

The optional *operator* defines how the properties are filtered, and only accepts "or" and "and". It will default to "and" if no operator is given.

**Example:** Shows only cards where `Color` == `Red` and `Rank` == `Queen`
```python
card, quantity = askCard({"Color":"Red","Rank":"Queen"}, "and")
if quantity == 0: return
table.create(card, x, y, quantity)
```

<a name="version" />
## version()

Returns the **STRING** version of OCTGN that the user is using.

```python
version = version()
print version
>>> "3.1.82.510"
```

<a name="gameversion" />
## gameVersion()

Returns the **STRING** version of the game definition that the user is using.

```python
version = gameVersion()
print version
>>> "1.0.2.0"
```

<a name="getglobalvariable" />
## getGlobalVariable(name)

(see [this link](definition.xml#wiki-globalvariables) for more information on OCTGN's GlobalVariable system.)

| Argument | Type    |Description |
|----------|---------|------------|
| name | string | The name of a game-defined Global Variable |

Returns the **STRING** stored data that is defined in the Game Definition as **.

NOTE: *name* is stored in OCTGN as a **STRING**, and will probably need to be converted back into its original type.  You can do this with Python's `eval(var)` method.

```python
cards = eval(getGlobalVariable("cardList"))
print cards
>>> ["Queen", "Jack", "10"]
```

<a name="setglobalvariable" />
## setGlobalVariable(name, value)

(see [this link](definition.xml#wiki-globalvariables) for more information on OCTGN's GlobalVariable system.)

| Argument | Type    |Description |
|----------|---------|------------|
| name | string | The name of a game-defined Global Variable |
| value | string | The value to store into the Global Variable |

NOTE: The variable MUST be converted to a **STRING** before it is stored via `setGlobalVariable()`.  You can do this with Python's `str(var)` method.

```python
cards = ["Queen", "Jack", "10"]
setGlobalVariable("cardList", str(cards))
```

<a name="setsetting" />
## setSetting(name, value)

| Argument | Type    |Description |
|----------|---------|------------|
| name | string | The name of a game setting |
| value | any type | A variable object to store into the named setting |

Stores a variable as a local game setting, identifiable by its *name*. All standard python object types are supported (string, int, list, etc...) EXCEPT DICTIONARIES (see note below).  Game settings are stored permanently and are retained when a game is closed, but are only readable by the local player.

examples of use:

```python
setSetting("MaleGender", True) // Stores a boolean True/False, in this case to store the player's gender.
```
```python
setSetting("PlayerAge", 25)  // Stores an integer value
```

NOTE!!! Python dictionaries currently break the settings file.  If you want to store a dictionary object as a setting, you MUST convert it to a .NET dictionary first! When you use getSetting, it will return as a Python Dictionary.

example of conversion:
```
   pythonDict = {"key": 3, "anotherkey": 73}
   netDict = Dictionary[str,int](pyDict)
```


<a name="getsetting" />
## getSetting(name, defaultValue)

| Argument | Type    |Description |
|----------|---------|------------|
| name | string | The name of a game setting |
| defaultValue | any type | A default value to return, if the setting doesn't exist yet |

Retrieves a previously-stored Game Setting with the specified name.  A *defaultValue* must be included, in the case where that Game Setting has not yet been created or stored, and should match the object type that would be expected.

Warning: Keep in mind [bug #968](https://github.com/kellyelton/OCTGN/issues/968)

examples of use:

`` age = getSetting("PlayerAge", 20) // Will return the stored variable, else default to 20.``

<a name="playsound" />
## playSound(name)


(see [this link](definition.xml#wiki-sounds) for more information on OCTGN's Sound system.)

| Argument | Type    |Description |
|----------|---------|------------|
| name | string | The name of a game-defined Sound |

Plays a sound with name as defined in the game definition.

```python
playSound('beep')
```

<a name="remotecall" />
## remoteCall(player, function, arguments)

Argument | Type | Description
---------|------|------------
player | [Player](OCTGN python api reference#player-class) | The player who will end up invoking the function
function | string | The name of the function that will be invoked
arguments| list | A list of arguments (of any object type) that will be passed to the remote player's function

Invokes a specific function on another players game. This is the recommended way to interact with objects(cards, piles, groups, tokens, etc) that are not controlled by the player calling this method.

**This is the only safe way to manipulate objects not controlled by the local player (`me`) and other methods will be deprecated in the future.**

Examples
```python
# This is a function that exists inside one of your definitions python files
def soundOff(id, play):
  notify("[{}]Sounds off {} (Started by {})".format(me,id,play));

# this is the call you would make to make all the players sounds turn off
def invokeSoundOff()
  i = 0
  for p in players
    remoteCall(p,"soundOff",[p._id,me])
    i = i+1

# if you run it
invokeSoundOff()

#You would get the results

# [player1]Sounds off 0 (Started by player1)
# [player2]Sounds off 1 (Started by player1)
```


----------

----------

<a name="playerClass" />
# PLAYER CLASS

All API functions in the Player Class require a Player object to be specified.

The Player class provides case-insensitive dynamic properties as shortcuts to game-defined piles and counters, assuming their names contains some invalid symbol such as a dot or a space)
``me.deck  --> me.piles['Deck']
  me.score --> me.counters['Score']``

``players`` is an unordered list of all player objects on the table.  ``players[0]`` is ALWAYS the local player, and is shortcutted by using ``me`` as the player object. For example, ``players[0].name == me.name == "your name"``

When scripts are to refer to the local player, ALWAYS use ``me``.


 FUNCTION | DESCRIPTION | VERSION ADDED
----------|-------------|---------------
[color](#playercolor) | Returns the color associated with that player |
[counters](#playercounters) | Returns dictionary of all the player's counters and their values |
[getGlobalVariable()](#playergetglobalvariable) | Returns the value of a player's game-defined global variable |
[hand](#playerhand) | Returns the player's HAND object for further manipulations |
[hasInvertedTable()](#playerhasinvertedtable) | Returns TRUE if the player is on the "inverted" side B of a two-sided table. |
[isActivePlayer](#playerisactiveplayer) | Returns TRUE if it's currently the player's turn (Active Player) |
[name](#playername) | Returns the player's name. |
[piles](#playerpiles) | Returns dictionary of all the player's piles and their OBJECTS for manipulations |
[setActivePlayer()](#playersetactiveplayer) | Passes the Active Turn status to another player. |
[setGlobalVariable()](#playersetglobalvariable) | Sets the LOCAL PLAYER ONLY's game-defined global variable. |

<a name="playername" />
## player.name

Returns the **STRING** nickname of this player.

```python
name = player.name
print name
>>> "Bobby86"
```

<a name="playercolor" />
## player.color

Returns a **STRING** representing the color assigned to the player, in #HEX notation (i.e. #000000).

```python
color = player.color
print color
>>> "#3A3A00"

<a name="playerhand" />
## player.hand
```

Returns the player's [Hand object](#handClass), or None if this game doesn't use hands.

```python
hand = me.hand
print hand[0].name
>>> "Ace of Spades" #the name of the first card in my hand
```

<a name="playercounters" />
## player.counters

{INCOMPLETE}

Read-only; dictionnary containing this player's counters. Keys are names (case-insensitive); Values are Counter object, that have two properties: name and value (settable).
If the counter name is a valid Python identifier, its value can be accessed directly from the Player object.

```python
      me.Score = 10
      me.counters['Score'].value += 1
```

<a name="playerpiles" />
## player.piles

{INCOMPLETE}

Read-only; Returns dictionary containing this player's piles. In this dictionary, the keys are pile names (case-insensitive); the values is the Pile object for that pile name.

NOTE: shared.piles will return a dictionary of all shared piles. 

<a name="playerhasinvertedtable" />
## player.hasInvertedTable()

Returns a boolean value determining if the player has an inverted table; *True* if the player is on the "inverted side" (side B) of a two-sided table.

Will always return *False* if the table is not two-sided.

```python
isInverted = me.hasInvertedTable()
print isInverted
>>> True
```

<a name="playerisactiveplayer" />
## player.isActivePlayer

Returns a boolean value determining if it is the player's turn (if it is currently that player's turn);

```python
isActive == me.isActivePlayer
print isActivePlayer
>>> False
```

<a name="playersetactiveplayer" />
## player.setActivePlayer()

Will pass the turn to the indicated player.  This function works identically to clicking the green "end turn" buttons on the player tabs, and will do nothing if you try to pass to the player who is already the active player.

NOTE: You cannot use this to take control of the turn, so me.setActivePlayer() will NEVER DO ANYTHING!

For 2 player games, you can use `players[1].setActivePlayer()` to pass the turn to your opponent (since they will always be the [1] index of the players list).

```python
players[1].setActivePlayer()
notify("{} passes the turn to {}.".format(me, players[1]))
>>> "Hugo passes the turn to Vincent."
```

<a name="playergetglobalvariable" />
## player.getGlobalVariable(name)

(see [this link](definition.xml#wiki-player) for more information on OCTGN's Player GlobalVariable system.)

| Argument | Type    |Description |
|----------|---------|------------|
| name | string | The name of a game-defined Global Variable |

Returns the **STRING** stored data that is defined in the Game Definition as **.

NOTE: *name* is stored in OCTGN as a **STRING**, and will probably need to be converted back into its original type.  You can do this with Python's `eval(var)` method.

```python
score = eval(me.getGlobalVariable("Score"))
print score
>>> 12
```

<a name="playersetglobalvariable" />
## player.setGlobalVariable(name, value)

(see [this link](definition.xml#wiki-player) for more information on OCTGN's Player GlobalVariable system.)

| Argument | Type    |Description |
|----------|---------|------------|
| name | string | The name of a game-defined Global Variable |
| value | string | The value to store into the Global Variable |

Stores the value into the Player's game-defined GlobalVariable.  **NOTE**: You can only set your own Player GlobalVariable, all other players are READ-ONLY.

**NOTE**: The variable MUST be converted to a **STRING** before it is stored via `player.setGlobalVariable()`.  You can do this with Python's `str(var)` method.

```python
score = me.counters['Score'].value
me.setGlobalVariable("Score", str(score))
```

----------

----------


<a name="groupClass" />
# GROUP CLASS

All API functions in the Group Class require a Group object to be specified.

In OCTGN, the Group class includes the [Table object](#tableClass), [Hand object](#handClass), and all [Pile object](#pileClass)s. Group classes behave like read-only collections. You can count the number of cards `len(table)`, access a specific card `me.Deck[3]`, take a slice `me.hand[2:5]` or iterate them `for c in table`.

Note that you can't modify this collection directly, use `card.moveTo()` and `card.moveToTable` instead.

The``<groupaction>` game action defined by the game definition will pass the Group object that the action is executed from as a parameter.  However, the bulk of these calls get filtered down to either the [Table class](#tableClass), [Hand class](#handClass), or [Pile class](#pileClass), depending on what group the function was executed from.

 FUNCTION | DESCRIPTION | VERSION ADDED
----------|-------------|---------------
[name](#groupname) | Returns the group's name. |
[player](#groupplayer) | Returns the owner of the group. |
[random()](#grouprandom) | Returns a random card inside the group. |

<a name="groupname" />
## group.name

Returns the name of the Group.

```python
name = group.name
print name
>>> "Hand"
```

<a name="groupplayer" />
## group.player

Returns the [Player object](#playerClass) of the owner of this Group.

```python
owner = group.player
notify("{} owns this card.".format(owner))
>>> "Marcel owns this card."
```

<a name="grouprandom" />
## group.random()

Returns a random [Card object](#cardClass) inside the group, or None if the group is empty.

```python
card = group.random()
card.moveToTable(0,0)
notify("{} randomly chose {}'s {} and moves it to the Table.".format(me, card.owner, card))
```

----------

----------


<a name="tableClass" />
# TABLE CLASS

All API functions in the Table Class require the Table object to be specified.

The `<groupaction>` game action defined by the game definition will pass the Table object to the python function as a parameter, if the action is being executed from the Table.

 FUNCTION | DESCRIPTION | VERSION ADDED
----------|-------------|---------------
[create()](#tablecreate) | creates new cards onto the table, then Returns those cards |
[offset()](#tableoffset) | Returns a new tuple (x,y) slightly offset from the input (x,y) |
[isTwoSided()](#tableistwosided) | Returns TRUE if 'Use Two-Sided Table" was enabled. |
[isInverted()](#tableisinverted) | Returns TRUE if if the table is inverted at the given y coordinate |
[setBoardImage()](#tablesetboardimage) | Changes the Board Image of the table | 3.1.69 17/08/2013

<a name="tablecreate" />
### table.create(guid, x, y, quantity = 1, persist = False)

| Argument | Type    |Description |
|----------|---------|------------|
| guid | string | The GUID of the card you want to create |
| x | integer | The table's x-coordinate to place the card |
| y | integer | The table's y-coordinate to place the card |
| quantity | integer | **(OPTIONAL)** The number of cards to create (defaults to 1) |
| persist | boolean | **(OPTIONAL)** Specify if the card should still exist after being moved off the table (defaults to False) |

This method will create a card on the table with the specified arguments.  It also returns the [Card object](#cardClass) (or list of Card objects if quantity is greater than 1) of the newly-created card.

As long as persist is False, the cards will vanish from the game when they leave the table via any method.

NOTE: If the GUID doesn't exist in the database, or quantity is 0, this method will return `None` instead.

```python
cards = table.create('dfa86825-5f00-414f-89ae-d5745a4efc8e', 6, 100, quantity = 2, persist = False)
for card in cards:
    notify("{} created {}.".format(me, card))
>>> "Zack created Cakeman."
>>> "Zack created Cakeman."
```

Use this function in tandem with [askCard()](#askcard) if you want the player to choose a card to create from a filtered list of the card database.

```python
guid = askCard({'Type': 'Token', 'HP': '25'}, 'and')
card = table.create(guid, 0, 0, 1)
notify("{} created {}.".format(me, card))
>>> "Bruce created Cakezilla."
```

<a name="tableoffset" />
### table.offset(x, y)

| Argument | Type    |Description |
|----------|---------|------------|
| x | integer | The x-value of the card |
| y | integer | the y-coordinate of the card |

Returns a tuple (x,y) of integer coordinates, slightly offset with respect to the input x and y parameters.

This method does a non-trivial work as it takes into account whether the table is two-sided, if y is in the inverted zone and the size of the cards.

{needs an example}

<a name="tableistwosided" />
### table.isTwoSided()

Returns True if the table was set to two-sided mode, else False.

```python
if table.isTwoSided():
    notify("The table is two-sided.")
else:
    notify("The table is NOT two-sided.")
>>> "The table is NOT two-sided.")
```

a name="tableisinverted" />
### table.isInverted(y)

| Argument | Type    |Description |
|----------|---------|------------|
| y | integer | a y-coordinate on the table |

Checks to see if the local player's Table is inverted at the specified y-coordinate, and will return True if it is inverted, else False.

{practical example needed}

<a name="tablesetboardimage" />
### table.setBoardImage(path)

| Argument | Type    |Description |
|----------|---------|------------|
| path | string | the path of the board image to switch to |

Changes the board image for the local player. For example, if your game wants to flip the board image upside-down depending on certain game conditions.

When writing the string for the path, a few important rules to keep in mind:
- double backslashes \\ must be used as path separators.
- If the image is bundled in the game definition, a relative path can be used.  Do not start the string with backslashes (i.e. use `table.setBoardImage('Board\\board2.jpg')`  )
- Although not recommended, you can also target images on the drive (i.e. `table.setBoardImage('c:\\imagepath\\image.png')`  )

----------

----------


<a name="pileClass" />
# PILE CLASS

All API functions in the Pile Class require a Pile object to be specified.

All Piles are specifically defined in the Game Definition, and none are included with OCTGN.  The Hand and Table are not considered to be piles.

The `<groupaction>` game action defined by the game definition will pass the Pile object to the python function as a parameter, if the action is being executed from a Pile.

 FUNCTION | DESCRIPTION | VERSION ADDED
----------|-------------|---------------
[top()](#piletop) | Returns top card OBJECT in the pile if count = None, else a list of top 'count' cards.  |
[bottom()](#pilebottom)  | Returns bottom card OBJECT in the pile if count = None, else a list of bottom 'count' cards. |
[shuffle()](#pileshuffle) | Securely shuffles the pile. |

<a name="piletop" />
### pile.top(count = None)

| Argument | Type    |Description |
|----------|---------|------------|
| count | integer | **(OPTIONAL)** Specifies how many cards from the top of the pile to select (default None) |

Selects *count* number of cards from the top of the deck, and returns an **Array** of those cards as [Card object](#cardClass)s.

If count is None, or not specified, it will return the top [Card object](#cardClass) of the pile (not an Array).

Will return *None* if the pile is empty.

```python
card = me.Deck.top()
card.moveTo(me.hand)
```
```python
cards = me.Deck.top(10)
for c cards:
    c.moveTo(me.Discard)
```

<a name="pilebottom" />
### pile.bottom()

| Argument | Type    |Description |
|----------|---------|------------|
| count | integer | **(OPTIONAL)** Specifies how many cards from the bottom of the pile to select (default None) |

Functionally similar to [pile.top()](#piletop), except it starts from the bottom of the pile instead of the top.

<a name="pileshuffle" />
### pile.shuffle()

Securely shuffles the pile.

```python
me.Deck.shuffle()
>>> "Clark's Deck is shuffled"
```

----------

----------

<a name="cardClass" />
# CARD CLASS

All API functions in the Card Class require a Card object to be specified.

The ```<cardaction>``` game action defined by the game definition will pass the Card object to the python function as a parameter, if the action is being triggered from a card (in any location).

|                                                                |                                DESCRIPTION                                               | DATE/VERSION ADDED |
|----------------------------------------------------------------|------------------------------------------------------------------------------------------|--------------------|
| [name](OCTGN python api reference#cardname)                    | Returns the chat-hoverable name of the card                                              |                    |
| [properties](OCTGN python api reference#cardproperties)        | Returns dictionary of all the card's custom properties and their values                  |                    |
| [owner](OCTGN python api reference#cardowner)                  | Returns the player OBJECT of the card's owner.                                           |                    |
| [controller](OCTGN python api reference#cardcontroller)        | Returns the player OBJECT of the card's current controller.                              |                    |
| [group](OCTGN python api reference#cardgroup)                  | Returns the group OBJECT that the card is currently located in.                          |                    |
| [markers](OCTGN python api reference#cardmarkers)              | Returns a DICTIONARY of all markers which can be edited via python.                      |                    |
| [isFaceUp (get)](OCTGN python api reference#cardisfaceup)      | Returns TRUE if the card is face-up.                                                     |                    |
| [isFaceUp (set)](OCTGN python api reference#cardisfaceup)      | Sets card as face-up if True, or face-down if False.                                     |                    |
| [alternate()](OCTGN python api reference#cardalternate)        | Returns the 'type' string (from the set XML) if a card is in an Alternate form, else "". |                    |
| [alternates()](OCTGN python api reference#cardalternates)      | Returns a LIST of all Alternate forms of the card, identified by their 'type' string.    |                    |
| [switchTo()](OCTGN python api reference#cardswitchto)          | Switches a card to the specified Alternate form                                          |                    |
| [highlight (get)](OCTGN python api reference#cardhighlight)    | Returns the current highlight color as a string.                                         |                    |
| [highlight (set)](OCTGN python api reference#cardhighlight)    | Sets the current highlight color in the #cardHEX format                                  |                    |
| [orientaion (get)](OCTGN python api reference#cardorientaion)  | Returns the current rotation of a card in 90 degree intervals.                           |                    |
| [orientaion (set)](OCTGN python api reference#cardorientaion)  | Sets the rotation of the card.                                                           |                    |
| [position](OCTGN python api reference#cardposition)            | Returns the x,y coordinates of the card.                                                 |                    |
| [moveToTable()](OCTGN python api reference#cardmovetotable)    | Moves a card to specified coordinates on the table.                                      |                    |
| [moveTo()](OCTGN python api reference#cardmoveto)              | Moves a card to a specified group. Top of piles if index = None.                         |                    |
| [moveToBottom()](OCTGN python api reference#cardmovetobottom)  | Moves a card to the BOTTOM of a specified PILE.                                          |                    |
| [arrow()](OCTGN python api reference#cardarrow)                | Draws an arrow from the card to another card. active = False will remove the arrow.      |                    |
| [setController()](OCTGN python api reference#cardsetcontroller)| Changes a card's controller.                                                             |                    |
| [getIndex](OCTGN python api reference#cardgetindex)            | Returns the current index (z-value) of the card in a group.                              |                    |
| [setIndex()](OCTGN python api reference#cardsetindex)          | Sets the current index (z-value) of the card in a group.                                 |                    |
| [select()](OCTGN python api reference#cardselect)              | Adds the card to the current selection.                                                  |                    |
| [target()](OCTGN python api reference#cardtarget)              | Targets the card, or removes target if active = False.                                   |                    |
| [targetedBy](OCTGN python api reference#cardtargetedby)        | Returns the player OBJECT who is targeting the card.                                     |                    |
| [width()](OCTGN python api reference#cardwidth)                | Returns the card's width as defined by the game.                                         |                    |
| [height()](OCTGN python api reference#cardheight)              | Returns the card's height as defined by the game.                                        |                    |
| [sendToBack()](OCTGN python api reference#cardsendtoback)      | Sends the card behind all other cards on the TABLE ONLY                                  |                    |
| [sendToFront()](OCTGN python api reference#cardsendtofront)    | Sends the card in front of all other cards on the TABLE ONLY                             |                    |
| [peek()](OCTGN python api reference#cardpeek)                  | Reveals the identity of the card to the local player while keeping it face-down.         |                    |

# Card class

The Card class provides dynamic properties to easily access game-defined properties, e.g. card.Type or card.Cost.
Those dynamic properties are case-insensitive. If the property name can't be used that way (i.e. it contains some invalid symbol such as a dot or a space), use the long syntax instead: card.properties["White Magic"].

###card.model

Read-only; returns the GUID (as a string) of the card type.

###card.name

Read-only; returns the name of the card.

###card.properties

Read-only; dictionary of custom properties as defined by the game. Keys are property names (case-insensitive); Values are actual properties values.

###card.owner

Read-only; player who owns that card.

###card.controller

Read-only; player who currently controls that card.

###card.group

Read-only; the group this card is currently in. 

Note: use moveTo() or moveToTable to change group.

###card.isFaceUp

True if the card is face up, False otherwise.
card.isFaceUp = not card.isFaceUp # Toggle the card face up / down

###card.alternate()
*New in Octgn 3.1*

If the card is in one of its Alternate forms, this will return the 'type' string of the alternate.

If the card is in its Original (default) form, this will return '' instead.

###card.alternates()
*New in Octgn 3.1*

Returns a list of all Alternate forms of a card, identified by their 'type' strings.

###card.switchTo()
*New in Octgn 3.1*

Swaps the card to its alternate form 'type', if one exists.
If type is empty, it will revert to its original form.

###card.peek()
*New in Octgn 3*

Reveals the identity of the card to the local player. This is identical to manually right-clicking and selecting "Peek at Card"

###card.setController()
*New in Octgn 3*

This function combines these built-in right-click actions: "pass control to --> player", and "take control" depending on who the current controller of the card is.  Will do nothing if the specified player already controls the card.

examples:
- card.setController(me)   #will take control of the card
- card.setController(players[1])   #will pass control to your opponent (in two-player games)

###card.orientation

One of the four constants Rot0, Rot90, Rot180 and Rot270. Note that those constants combine: Rot270 = Rot180 | Rot90.
```
card.orientation = Rot90 # Set orientation
card.orientation ^= Rot90 # Toggle
card.orientation |= Rot180 # Flip card
card.orientation &= ~Rot180 # Unflip card
```

###card.highlight

Read or write a color in format "#rrggbb" (hex) which is used to highlight the card, or None.
It is advised to declare constants to ease using this property.

```python
      AttackColor = "#ff0000" # Red
      card.highlight = AttackColor
      position
```

###card.position

Read-only; couple (x, y) indicating the card's position on table. Use moveToTable(x,y) to move the card.

###card.sendToBack()

Only works on table. Sends the card behind all other cards on the table.

###card.sendToFront()

Only works on table. Sends the card on top of all other cards on the table.

###card.getIndex

Gets the index of the card in the pile or group. index is an integer value >=0.

NOTE: This can change after getting the index if a card is moved, added or removed from the table in any fashion.

###card.setIndex(index)

Only works on table. Moves the card to index index. Index is the z coordinate of the card, or how far from the top the card is located. 0 is the bottom of all cards. 

###card.markers

Read-only; a dictionary containing all markers set on the card, and the quantity associated with them.
Keys are a couple ("name", "guid") used to identify the specific marker; Values are the quantity of markers (can be set).
To create a new key (adding a new marker to the card) you can either use askMarker() or create a constant.

```python
      DamageMarker = ("Damage", "fabd2965-929e-4ee9-b69c-e278e3cd4098")
      card.markers[DamageMarker] += 1
```

The GUIDs for OCTGN's internal markers are "00000000-0000-0000-0000-00000000000#" where # is:

      1 - white
      2 - blue
      3 - black
      4 - red
      5 - green
      6 - orange
      7 - brown
      8 - yellow

###card.moveTo()

Move the card to group or change index inside group.
If index is None the card is moved to the top of piles, and to the end of hands.

###card.moveToBottom()

Move the card to the bottom of pile.

###card.arrow()

draws an arrow from `card`, pointing to `targetCard`.  `active` defaults to `True`

Will remove an arrow pointing from `card` to `targetCard` if `active` is set to `False`.  Note that this won't remove arrows pointing to OTHER cards.

###card.moveToTable()

Move the card to the table at position (x, y).
faceDown can be used to move a card to the table face down.

```python
       #moves the card facedown to the table at (300,-150).
       card.moveToTable(300,-150,True)
```

###card.select()

Adds the card to current selection.

###card.target()

Targets the card. If active is False remove all targets from the card.

###card.targetedBy

This read-only property contains the player targeting this card, or None if the card is not targeted.

      if card.targetedBy == me:
        card.markers[ChargeMarker] += 1

###card.width()

Static method; returns the card width as defined by the game.

###card.height()

Static method; returns the card height as defined by the game.



# EXTRA STUFF

### Tip: how to select cards

Python has nice comprehensions to select objects. Here's a way to get all Land cards you control on the table:

```python
tableLands = [card for card in table
         if card.controller == me
         and re.search(r'\bLand\b', card.type)]
```

You can then iterate through them in a loop:

```python
for card in tableLands: card.moveTo(me.Discard)
```
or count them

```python
notify("You've got {} lands on the table".format(len(tableLands)))
```

you can even use on-the-fly list comprehensions to reveal cards from a player's hand without having to put them on the table first.

```python
notify("{} is holding the following actions in their hand: {}".format(me,[card.name for card in me.hand if card.Type == 'Action']))
```
etc...
### Re

re is the Regular Expression engine built-into Python, which is very useful to perform text matching. You need to import it first:

```python
    import re
```

The expression above: re.search(r'\bHero\b', card.type) checks whether the word 'Hero' (\b are marking word boundaries in a RegExp) appears into card.type.