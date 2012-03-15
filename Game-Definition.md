# Package contents

The package relationships must link to the [[XML Game Description]]. The type of this relationship must be http://schemas.octgn.org/game/definition 

The XML definition has relationships to various game media, e.g. card backs, icons, ...

# Content Types

A typical [[OPC]] [Content_Types.xml] for an OCTGN game definition looks like this:


    <?xml version="1.0" encoding="UTF-8" standalone="yes"?>
    <Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types">
        <Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml" />
        <Default Extension="png" ContentType="image/png" />
        <Default Extension="jpg" ContentType="image/jpeg" />
        <Default Extension="wdp" ContentType="image/vnd.ms-photo" />
        <Default Extension="xml" ContentType="text/xml" />
        <Default Extension="o8d" ContentType="octgn/deck" />
        <Default Ext``ension="py" ContentType="text/x-python" />
        <Default Extension="txt" ContentType="text/plain" />
      </Types>


# Files and Folders

The o8g files must contain the following files and folders. When creating the archive it is important to select the files directly and not the folder they are located in. File names (and presumably folder names too) may not contain spaces

     + [Content_Types].xml
     + .xml (XML game description)
     + _rels
     . + .rels
     . + .xml.rels

Further folders to structure the contents are possible but not required. Often module creators define additional folders like "groups", "counters" and "cards" to hold the respective images. The contents of a "Blue Moon" game module might look like this:


     + [Content_Types].xml
     + bluemoon.xml
     + _rels
     | + .rels
     | + bluemoon.xml.rels
     |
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

# Game Rules

The Game Definition can define a plain text document to serve as the "Game Rules".  This is a specialized button that appears under the "Help" tab of the in-game ribbon.  To include a link to the Game Rules document in a game definition, you must add the following lines:

Under [Content_Types].xml :

    <Default Extension="txt" ContentType="text/plain" /> 

Under _rels/{gamename}.xml.rels :

    <Relationship Target="/rules.txt" Id="rul" Type="http://schemas.octgn.org/game/rules" /> 

NOTE: The target text document can be any filename, just make sure it matches the name of the text file!