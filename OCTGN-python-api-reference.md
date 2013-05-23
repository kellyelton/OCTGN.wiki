Quick-Jump:
[Global](OCTGN python api reference#global-class)
[Player](OCTGN python api reference#player-class)
[Group](OCTGN python api reference#group-class)
[Table](OCTGN python api reference#table-class)
[Pile](OCTGN python api reference#pile-class)
[Card](OCTGN python api reference#card-class)


# GLOBAL CLASS
|                                                |                                DESCRIPTION                                 | DATE/VERSION ADDED |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------|--------------------|
| [mute()](OCTGN python api reference#mute)                           | Mute's OCTGN's automatic chat log notifications.                           |                    |
| [notify()](OCTGN python api reference#notify)                       | Sends a notification message to all players.                               |                    |
| [whisper()](OCTGN python api reference#whisper)                     | Sends a notification message to the local player.                          |                    |
| [rnd()](OCTGN python api reference#rnd)                             | Generates a random number between two integers.                            |                    |
| [webRead()](OCTGN python api reference#webread)                     | Reads the contents of a URL and the HTTP status code.                      |                    |
| [openUrl()](OCTGN python api reference#openurl)                     | Opens the URL in your default browser.                                     |                    |
| [confirm()](OCTGN python api reference#confirm)                     | Creates a yes/no dialog box                                                |                    |
| [askInteger()](OCTGN python api reference#askinteger)               | Creates a dialog box to input a number                                     |                    |
| [askMarker()](OCTGN python api reference#askmarker)                 | Shows a dialog box so that the user can choose a marker type and quantity. |                    |
| [askCard()](OCTGN python api reference#askcard)                     | Shows a dialog box so that the user can choose a card type and quantity.   |                    |
| [version()](OCTGN python api reference#version)                     | Returns OCTGN's current version                                            |                    |
| [gameVersion()](OCTGN python api reference#gameversion)             | Returns the game definition's current version                              |                    |
| [getGlobalVariable()](OCTGN python api reference#getglobalvariable) | Returns the value of a game-defined global variable                        |                    |
| [setGlobalVariable()](OCTGN python api reference#setglobalvariable) | Sets the value of a game-defined global variable                           |                    |
| [turnNumber()](OCTGN python api reference#turnnumber)               | Returns the internal turn count                                            |                    |

###mute()

Stops OCTGN from automatically logging messages. This only applies to the context of the executed action and OCTGN is automatically "unmuted" when it ends.
If you want to "unmute" during the execution of the action, mute() returns a context manager usable in with statement:

```python
      with mute()
        pass # Here OCTGN is muted
      pass # Here it isn't
```

###notify()

Writes message in the chat log.
If you use the built-in format function to create your message, Players are automatically replaced by their nicknames and Cards are replaced by their name, in a "hoverable" way.

```python
      notify("{} plays {} from his hand.".format(me, card))
```

###whisper()

Writes message in the chat log of the local player only. See also notify.

###rnd()

Returns a random number between min and max inclusive.
This method is generally better than Python's built-in functions because it is distributed. Other players can check that you don't cheat while choosing the number.

###webRead()

NEW IN 3.0.1.25: a timeout period, in milliseconds, can now be included.

This method reads the contents of a web page at the specified url and returns a tuple (contents, code), where code is HTTP status code for that page (404, 403, 500 and 200 are currently supported). 

The intended purpose of this method is to allow python to read .txt files hosted online, to allow more dynamic scripting without having to force game definition updates.  There may be many other uses as well.

NOTE:  Only .txt files are recommended to be used with webRead.

###openUrl()
*New in Octgn 3*

Opens the user's default web browser to the specified URL.  It asks the user's permission first to allow for URL verification.  Please be responsible when using this method.

###turnNumber()
*New in Octgn 3*

Read-only: Returns the current turn number as an integer (from the internal turn counter) 

###confirm()

Asks the user a confirmation, displaying message in a dialog box.
Returns True if the user answers Yes, False otherwise.

###askInteger()

Shows a dialog box with question and defaultAnswer. The user must provide a positive integer.
Returns the provided integer, or None if the user closes the window instead.

```python
      count = askInteger("Draw how many cards?", 7)
      if count == None: return
      for c in me.Deck.top(count): c.moveTo(me.hand)
```

###askMarker()

Shows a dialog box so that the user can choose a marker type and quantity.
Returns a couple (marker, quantity) or (None, 0) if the user doesn't choose any marker (closes the window).

```python
      marker, qty = askMarker()
      if qty == 0: return
      card.markers[marker] += qty
```

###askCard()

_This function is case insensitive_

properties: `dict[string,string]` - `{"a":"b","c":"d"}`

operator: `"and","or",None(defaults to "and")`

Shows a dialog so that the user can choose a card type and quantity.  Cards are pulled from the card database and filtered based on property matches listed in the dictionary.
After the player selects a card from the dialog, it returns a couple (card, quantity), or (None, 0) if the user doesn't choose any card (i.e. closes the window).

The `properties` parameter should follow the proper Python syntax for dictionaries.  You may pass a pre-defined dictionary as a variable.  Having multiple keys in the dictionary allows filtering of multiple properties, and the `operator` defines how the properties are filtered (either "And" or "Or" logic).

**Example:** Shows only cards where `Color` == `Red` and `Rank` == `Queen`
```python
      card, quantity = askCard({"Color":"Red","Rank":"Queen"},"and")
      if quantity == 0: return
      table.create(card, x, y, quantity)
```

###version()
*New in Octgn 3*

Returns the version of OCTGN that the user is using.

###gameVersion()
*New in Octgn 3*

Returns the version of the game definition that the user is using. 

###getGlobalVariable()
*New in Octgn 3*

returns the variable stored in the server's globalVariables.

NOTE: The global variables are stored as strings and must be converted to the data type you require (int, dict, list, etc.) after calling this function.

###setGlobalVariable()
*New in Octgn 3*

stores the value into the variable defined in the server's globalVariables.

NOTE: setGlobalVariable stores the variable as a string.


# PLAYER CLASS
|                                                |                                DESCRIPTION                                 | DATE/VERSION ADDED |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------------|--------------------|
| [name](OCTGN python api reference#player.name)                               | Returns the player's name.                                                       |                    |
| [color](OCTGN python api reference#player.color)                             | Returns the color associated with that player.                                   |                    |
| [hand](OCTGN python api reference#player.hand)                               | Returns the player's HAND object for further manipulations                       |                    |
| [counters](OCTGN python api reference#player.counters)                       | Returns dictionary of all the player's counters and their values                 |                    |
| [piles](OCTGN python api reference#player.piles)                             | Returns dictionary of all the player's piles and their OBJECTS for manipulations |                    |
| [hasInvertedTable()](OCTGN python api reference#player.hasinvertedtable)   | Returns TRUE if the player is on the "inverted" side B of a two-sided table.     |                    |
| [isActivePlayer](OCTGN python api reference#player.isactiveplayer)           | Returns TRUE if it's currently the player's turn (Active Player)                 |                    |
| [getGlobalVariable()](OCTGN python api reference#player.getglobalvariable) | Returns the value of a player's game-defined global variable                     |                    |
| [setGlobalVariable()](OCTGN python api reference#player.setglobalvariable) | Sets the LOCAL PLAYER ONLY's game-defined global variable.                       |                    |
| [setActivePlayer()](OCTGN python api reference#player.setactiveplayer)     | Passes the Active Turn status to another player.                                 |                    |

The Player class provides dynamic properties to easily access game-defined piles and counters, e.g. me.Deck or me.Score.
Those dynamic properties are case-insensitive. If the pile or counter name can't be used that way (i.e. it contains some invalid symbol such as a dot or a space), use the long syntax instead: me.piles["Discard Pile"] or me.counters["Victory Points"] . Note that the hand is a regular property, hence it IS case-sensitive. Always use: me.hand.

###player.name

Read-only; nickname of this player.

###player.color
*New in Octgn 3*

Read-only; a string representing the color assigned to the player. Returns a color formated in html notation: #000000.

###player.hand

Read-only; instance of Hand, or None if this game doesn't use hands.

###player.counters

Read-only; dictionnary containing this player's counters. Keys are names (case-insensitive); Values are Counter object, that have two properties: name and value (settable).
If the counter name is a valid Python identifier, its value can be accessed directly from the Player object.

```python
      me.Score = 10
      me.counters['Score'].value += 1
```

###player.piles

Read-only; dictionnary containing this player's piles. Keys are names (case-insensitive); Values are Pile instances.

###player.hasInvertedTable()
*New in Octgn 3*

Read-only; a boolean value determining if the player has an inverted table. 

NOTE:Will return TRUE if the player is on the "inverted side" (side B)of a two-sided table. 

###player.isActivePlayer
*New in Octgn 3*

Read-only; a boolean value determining if it is the player's turn.

###player.setActivePlayer()
*New in Octgn 3*

Will pass the turn to the indicated player.  This function works identically to clicking the green "end turn" buttons on the player tabs, and will do nothing if you try to pass to the player who is already the active player.

NOTE: This function is used to PASS THE TURN only! You cannot use it to take control of the turn, so me.setActivePlayer() will NEVER DO ANYTHING!

For 2 player games, always use players[1].setActivePlayer() to pass the turn to your opponent (who is always at the [1] index of the players list.

###player.getGlobalVariable()
*New in Octgn 3*

returns the variable stored in the player class's globalVariables. Python can read the variable stored by any player via:

```python
    player.getGlobalVariable(variable)
```

NOTE: The global variables are stored as strings and must be converted to the data type you require (int, dict, list, etc.) after calling this function.

###player.setGlobalVariable()
*New in Octgn 3*

stores the value into the variable defined in the player class's globalVariables.

NOTE: setGlobalVariable stores the variable as as string.

NOTE: You can only store or modify variables in your own class, i.e.

```python
    me.setGlobalVariable(variable, value)
```

# GROUP CLASS

|                                                |                                DESCRIPTION                                 | DATE/VERSION ADDED |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------|--------------------|
| [name](OCTGN python api reference#group.name)         | Returns the group's name.               |                    |
| [player](OCTGN python api reference#group.player)     | Returns the owner of the group.         |                    |
| [random()](OCTGN python api reference#group.random) | Returns a random card inside the group. |                    |

Group classes behave like read-only collections. You can count the number of cards len(table), access a specific card me.Deck[3], take a slice me.hand[2:5] or iterate them for c in table.

Note that you can't modify this collection directly, use card.moveTo() and card.moveToTable instead.

###group.name
Read-only; the name of this group.

###group.player

Read-only; the owner of this group.

###group.random()

Returns a random card inside the group, or None if the group is empty.

# TABLE CLASS

|                                                |                                DESCRIPTION                                 | DATE/VERSION ADDED |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------|--------------------|
|     [create()](OCTGN python api reference#table.create)     |     creates new cards onto the table, then Returns those cards     |  |
| [offset()](OCTGN python api reference#table.offset)         | Returns a new tuple (x,y) slightly offset from the input (x,y)     |  |
| [isTwoSided()](OCTGN python api reference#table.istwosided) | Returns TRUE if 'Use Two-Sided Table" was enabled.                 |  |
| [isInverted()](OCTGN python api reference#table.isinverted) | Returns TRUE if if the table is inverted at the given y coordinate |  |


###table.create()

Creates quantity new cards on the table, at position (x, y).
If persist is False, the cards vanish when they leave the table.
Each card created is of type given by model, which is a guid (as string). You can either pass a constant, or ask the user to choose such a guid by using askCard().
This method returns the newly created cards for further manipulation by the script. If quantity is 1 the card is directly returned. Otherwise an array of Card is returned. If the model/guid doesn't exist in the database, this method will return None instead.

###table.offset()

Returns a new couple (x,y) slightly offset with respect to the (x,y) input position.
This method does a non-trivial work as it takes into account whether the table is two-sided, if y is in the inverted zone and the size of the cards.

###table.isTwoSided()
*New in Octgn 3*

Returns true if the table is two-sided. 

###table.isInverted()

Returns true if the table is inverted at the y coordinated specified. 

# PILE CLASS

|                                                |                                DESCRIPTION                                 | DATE/VERSION ADDED |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------|--------------------|
|     [top()](OCTGN python api reference#pile.top())     |    Returns top card OBJECT in the pile if count = None, else a list of top 'count' cards.    |
| [bottom()](OCTGN python api reference#pile.bottom())   | Returns bottom card OBJECT in the pile if count = None, else a list of bottom 'count' cards. |
| [shuffle()](OCTGN python api reference#pile.shuffle()) | Securely shuffles the pile.                                                                  |


###pile.top()

If count is None returns the top card of the pile, or None if the pile is empty.
Otherwise returns an array with the top count cards (as much as possible).

```python
      me.Deck.top().moveTo(me.hand)
      for c in me.Deck.top(10): c.moveTo(me.Discard)
```

###pile.bottom()

If count is None returns the bottom card of the pile, or None if the pile is empty.
Otherwise returns an array with the bottom count cards (as much as possible).
See "Top" for examples.

###pile.shuffle()

Securely shuffles the pile. 

# CARD CLASS

|                                                |                                DESCRIPTION                                 | DATE/VERSION ADDED |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------|--------------------|
| [name](OCTGN python api reference#card.name)                         | Returns the chat-hoverable name of the card                                              |
| [properties](OCTGN python api reference#card.properties)             | Returns dictionary of all the card's custom properties and their values                  |
| [owner](OCTGN python api reference#card.owner)                       | Returns the player OBJECT of the card's owner.                                           |
| [controller](OCTGN python api reference#card.controller)             | Returns the player OBJECT of the card's current controller.                              |
| [group](OCTGN python api reference#card.group)                       | Returns the group OBJECT that the card is currently located in.                          |
| [markers](OCTGN python api reference#card.markers)                   | Returns a DICTIONARY of all markers which can be edited via python.                      |
| [isFaceUp (get)](OCTGN python api reference#card.isfaceup)     | Returns TRUE if the card is face-up.                                                     |
| [isFaceUp (set)](OCTGN python api reference#card.isfaceup)     | Sets card as face-up if True, or face-down if False.                                     |
| [alternate()](OCTGN python api reference#card.alternate)           | Returns the 'type' string (from the set XML) if a card is in an Alternate form, else "". |
| [alternates()](OCTGN python api reference#card.alternates)         | Returns a LIST of all Alternate forms of the card, identified by their 'type' string.    |
| [switchTo()](OCTGN python api reference#card.switchto)             | Switches a card to the specified Alternate form                                          |
| [highlight (get)](OCTGN python api reference#card.highlight)   | Returns the current highlight color as a string.                                         |
| [highlight (set)](OCTGN python api reference#card.highlight)   | Sets the current highlight color in the #card.HEX format                                      |
| [orientaion (get)](OCTGN python api reference#card.orientaion) | Returns the current rotation of a card in 90 degree intervals.                           |
| [orientaion (set)](OCTGN python api reference#card.orientaion) | Sets the rotation of the card.                                                           |
| [position](OCTGN python api reference#card.position)                 | Returns the x,y coordinates of the card.                                                 |
| [moveToTable()](OCTGN python api reference#card.movetotable)       | Moves a card to specified coordinates on the table.                                      |
| [moveTo()](OCTGN python api reference#card.moveto)                 | Moves a card to a specified group. Top of piles if index = None.                         |
| [moveToBottom()](OCTGN python api reference#card.movetobottom)     | Moves a card to the BOTTOM of a specified PILE.                                          |
| [arrow()](OCTGN python api reference#card.arrow)                   | Draws an arrow from the card to another card. active = False will remove the arrow.      |
| [setController()](OCTGN python api reference#card.setcontroller)   | Changes a card's controller.                                                             |
| [getIndex](OCTGN python api reference#card.getindex)                 | Returns the current index (z-value) of the card in a group.                              |
| [setIndex()](OCTGN python api reference#card.setindex)             | Sets the current index (z-value) of the card in a group.                                 |
| [select()](OCTGN python api reference#card.select)                 | Adds the card to the current selection.                                                  |
| [target()](OCTGN python api reference#card.target)                 | Targets the card, or removes target if active = False.                                   |
| [targetedBy](OCTGN python api reference#card.targetedby)             | Returns the player OBJECT who is targeting the card.                                     |
| [width()](OCTGN python api reference#card.width)                   | Returns the card's width as defined by the game.                                         |
| [height()](OCTGN python api reference#card.height)                 | Returns the card's height as defined by the game.                                        |
| [sendToBack()](OCTGN python api reference#card.sendtoback)         | Sends the card behind all other cards on the TABLE ONLY                                  |
| [sendToFront()](OCTGN python api reference#card.sendtofront)       | Sends the card in front of all other cards on the TABLE ONLY                             |
| [peek()](OCTGN python api reference#card.peek)                     | Reveals the identity of the card to the local player while keeping it face-down.         |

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

###card.getIndex()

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

# Important Guidelines

As of OCTGN 0.9, the Python scripts do not enforce controlship on the object they manipulate. It is not safe to change the state of cards or groups you don't control, even though the script would let you do that. The only functions that are safe to use on elements you don't control are target, highlight, counters and markers manipulations. Of course you can read the state of any element.
So be very careful to always filter the cards you touch. DO NOT use (c for c in table); DO use (c for c in table if c.controller == me).

In general you want to use OCTGN-provided rnd(min, max) function to randomly choose a number rather than Python's built-in functions. This is because rnd() is a distributed operation and other players can check that you don't cheat when choosing the number.

Avoid keeping references to cards in the game. Remember that between script executions, or even during asynchronous operations such as shuffle(), rnd() or reveal(), the game state may change and cards may be destroyed, moved, and so on. Not following this guideline may lead to your script crashing.

# Tip: how to select cards

Python has nice comprehensions to select objects. Here's a way to get all Land cards you control on the table:

```python
      cards = (card for card in table
                    if card.controller == me
                    and re.search(r'\bLand\b', card.type))
```

re is the Regular Expression engine built-into Python, which is very useful to perform text matching. You need to import it first:

```python
    import re
```

The expression above: re.search(r'\bHero\b', card.type) checks whether the word 'Hero' (\b are marking word boundaries in a RegExp) appears into card.type.

# Global functions



## me
Player variable representing the local player. You should not overwrite its value.

## table

Table variable representing the table. You should not overwrite its value.

## players

An array of type Player representing an unordered list of all players in the game. 