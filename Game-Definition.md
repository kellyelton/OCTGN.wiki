# Files and Folders

Note: There is a tool that hasn't yet been released, but is inside of the octgn repo, called o8build. It will automatically pack a game into the proper packages for both manual installs and feeds. As soon as it is released we will update this wiki with a link, or you can build it yourself. It currently doesn't properly check the set files, but will package them. More info when available.

The o8g files must contain the following files and folders. File names (and presumably folder names too) may not contain spaces.

     + definition.xml (XML game description, must be all lowercase, and must use this name)
     + Sets (Any sets you want to include in your game. It is best to include them all, as there is no built in way to install a set by itself.)
     | + SetGuid (aka 2fd05c02-2f0e-4fc5-8201-e0a4a80e9951)
       | + Set Files

Further folders to structure the contents are required to add more files to your game. The only file allowed in the root of an o8g is `definition.xml`. Often module creators define additional folders like "groups", "counters" and "cards" to hold the respective images. The contents of a "Blue Moon" game module might look like this:


     + definition.xml
     + cards
     | + back.png
     |
     + counters
     | + crystal.png
     | + reddragon.png
     | + greendragon.png
     | + bluedragon.png
     |
     + groups
     | + hand.png
     | + draw.png
     | + discard.png
     |
     + scripts
     . + actions.py

# Game Rules & Help [Current implementation depreciated, please stay tuned for appropriate usage]

The Game Definition can define a plain text document to serve as the "Game Rules" and/or "Game Help".  These are specialized buttons that appears under the "Help" tab of the in-game ribbon.  To include a link to the Game Rules document in a game definition, you must add the following lines:

Under [Content_Types].xml :

```xml
    <Default Extension="txt" ContentType="text/plain" /> 
```

Under _rels/.rels :

```xml
    <Relationship Target="/rules.txt" Id="rul" Type="http://schemas.octgn.org/game/rules" /> 
```

To add a window for Game Help (keyboard shortcuts, faq's, etc.):

```xml
    <Relationship Target="/help.txt" Id="hlp" Type="http://schemas.octgn.org/game/rules" /> 
```

NOTE: The only change for adding a help document is the "Id" & "Target".

NOTE: The target text document can be any filename, just make sure it matches the name of the text file!

# Custom Fonts

You can add up to two custom fonts to include with your game definition. One font affects the context menu (right click menu) the other will affect the chat window. To do this include 1 or 2 fonts into the root of the definition directory. Both fonts need to be TrueType (file extension is .ttf). Both fonts can be named anything you want. Preferably they should keep the original filename. In order for the game to see these fonts you must do the following.

Add these lines to the `definition.xml` file:

```xml
  <fonts>
    <font src="/fonts/Western-Regular.ttf" size="11" target="context" />
    <font src="/fonts/Western-Regular.ttf" size="11" target="chat" />
  </fonts>
```

# Custom Properties

The game definition can define custom properties for cards.

Some temp notes:

	17:30 <brine> I think ignoretext hides it from that little search box in the pile view windows

	17:31 <brine> _maybe_ hides it from the deck editor columns, doubt it though

	17:32 <brine> and textkind parses the value for the sealed deck editor

	17:33 <brine> like if my subtype was Elf Warrior, it would split it apart for the check boxes

	17:34 <brine> textKind (FreeText (default)/Tokens/Enum. Helps OCTGN treat String properties correctly. FreeText is any text; Tokens means that the property contains space-separated values (e.g. card type may be "Beastfolk Warrior", or color may be "Blue Yellow"); Enum means the string is a restricted set of possible values (e.g. rarity is "Rare", "Common" or "Uncommon").)

	17:35 <brine> haven't had a chance to test and see if they still work properly

	17:41 <brine> yeah still good

	17:44 <brine> freetext properties are ignored in the sealed deck editor filter