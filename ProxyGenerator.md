**Documentation is in the process of being written.**
**So not complete yet.**

The proxy generator.

#Table of contents
1. [Overview](ProxyGenerator#overview)  
2. [Block Elements](ProxyGenerator#block-elements)  
3. [Templates](ProxyGenerator#templates)
4. [Example XML](ProxyGenerator#example-xml)    

#Overview

This is an option that can be used for definitions to generator mock cards with actual card data.
I will try and explain how it is used.

Starting with the basic xml layout and then explaining the different tags in detail.

The basic framework:
```xml
<?xml version="1.0" encoding="utf-8" ?>
<templates>
  <blocks>
    <block type="" id="" src=""> <!-- a block that will be linked in the templates -->
      <!-- various options for a block are placed here -->
    </block>
  </blocks>
  <template src="" default="True">
    <matches>
      <match name="property" value="" /><!-- match a template to a specified property and value-->
    </matches>
    <overlayblocks>
      <link block="" /><!-- the blocks for overlays are linked here like this -->
    </overlayblocks>
    <textblocks>
      <link block="" concentate=""><!-- the blocks for text are linked here like this -->
        <property name=""  /><!-- The property defined on a card to be placed here -->
      </link>
    </textblocks>
  </template>
</templates>
```

Template are made up of various blocks which can then be linked in any number of templates.
For example you can have a default location of the card name. You define it once and then link it in the template you want to use.  

[Table of contents](ProxyGenerator#table-of-contents)  
#Block elements
Currently block elements have a few attributes of which most are mandatory and some are optional depending on the type of block defined.  
Attributes:  
1. **type** Mandatory attribute. This defines what sort of block it is. Can only be set to _overlay_ or _text_. Overlay blocks are used for constructing an image made of various parts. And the text blocks are used to define where on the image you want text to appear.  
2. **id** Mandatory attribute. This is the id to be used for linking it in various templates. Has be be a unique id not used in any other blocks.  
3. **src** Optional attribute. This is only used if type is set to overlay. It should contain a relative path to the image file you want to use in constructing the card.  
Overlay block:  
```xml
<block type="overlay" id="overlay1" src="path/to/image">
```
Text block:  
```xml
<block type="text" id="overlay1">
```

block elements can have various sub elements defining where they should be placed and for text blocks you can also define the text color, a rectangle to be used with word wrap and a border to be drawn around the text in a different color to improve readability.  

The elements are:  
1. **location** Mandatory element. Where the block should be placed.  
2. **text** Optional element. What color the text should be and what font size.  
3. **border** Optional element. Draw a border around the text with a specified color and thickness.   
4. **wordwrap** Optional element. Define a rectangle of a specified height and width to apply word wrapping in.  

Now to describe the elements used in blocks in detail.  

The location element:  
Attributes:  
1. **x** Mandatory attribute. The placement of the block on the _x_ axis.  
2. **y** Mandatory attribute. The placement of the block on the _y_ axis.  
```xml
<location x="0" y="0" />
```

The text element:  
Attributes:  
1. **color** Mandatory attribute. The color of the text in a html color format. The # at start of the color code is mandatory.  
2.  **size** Mandatory attribute. The size of the font in _em_. 
```xml
<text color="#FFFFFF" size="12" />
```

The border element:  
Attributes:  
1. **color** Mandatory attribute. The color of the border to be drawn around the text in html color format. The # at the start of the color code is mandatory.  
2. **size** Mandatory attribute. The size in _pixels_ of the border to be drawn.  
```xml
<border color="#000000" size="2" />
```

The wordwrap element:  
Attributes:  
1. **height** Mandatory attribute. The height of the rectangle to word wrap in.  
2. **width** Mandatory attribute. The width of the rectangle to word wrap in.  
```xml
<wordwrap height="150" width="300" />
```


[Table of contents](ProxyGenerator#table-of-contents)  
#Templates
A template defines how all the various blocks are placed on a card both for images that get merged into one and the various text that should be used by a specific template. Also which template should be used based on rules you define for the selection.  


[Table of contents](ProxyGenerator#table-of-contents)  
#Example xml
```xml
<?xml version="1.0" encoding="utf-8" ?>
<templates>
  <blocks>
    <block type="overlay" id="colorlesstextbox" src="proxy/textbox/colorless.png">
		<location x="0" y="0" />
    </block>
	<block type="overlay" id="colorlesstypeline" src="proxy/typeline/colorless.png">
		<location x="0" y="0" />
	</block>
	<block type="overlay" id="colorlesspt" src="proxy/pt/colorless.png">
		<location x="300" y="500" />
	</block>
	<block type="overlay" id="redtextbox" src="proxy/textbox/red.png">
		<location x="0" y="0" />
    </block>
	<block type="overlay" id="redtypeline" src="proxy/typeline/red.png">
		<location x="0" y="0" />
	</block>
	<block type="overlay" id="redpt" src="proxy/pt/red.png">
		<location x="300" y="500" />
	</block>
    <block type="text" id="title">
      <location x="40" y="34" />
	  <text color="#000000" size="15" />
	  <border color="#FFFFFF" size="2" />
    </block>
	<block type="text" id="cost">
      <location x="295" y="34" />
	  <text color="#000000" size="15" />
	  <border color="#FFFFFF" size="2" />
    </block>
	<block type="text" id="cardtype">
		<location x="40" y="300" />
		<text color="#000000" size="15" />
		<border color="#FFFFFF" size="2" />
    </block>
	<block type="text" id="text">
      <location x="40" y="330" />
	  <text color="#000000" size="15" />
	  <border color="#FFFFFF" size="2" />
	  <wordwrap height="150" width="300" />
    </block>
	<block type="text" id="PTBox">
      <location x="300" y="470" />
	  <text color="#000000" size="15" />
	  <border color="#FFFFFF" size="2" />
    </block>
  </blocks>
  <template src="proxy/border/colorless.png" default="True">
    <matches>
      <match name="Color" value="value" />
      <match name="property2" value="value" />
    </matches>
    <overlayblocks>
      <link block="colorlesstextbox" />
      <link block="colorlesstypeline" />
	  <link block="colorlesspt" />
    </overlayblocks>
    <textblocks>
	  <link block="title">
	   <property name="Name" />
	  </link>
	  <link block="cost">
	   <property name="Cost" />
	  </link>
      <link block="cardtype" concentate=" - ">
        <property name="Type" />
		<property name="Subtype" />
      </link>
	  <link block="text">
	   <property name="Rules" />
	  </link>
	  <link block="PTBox">
	   <property name="PTBox" />
	  </link>
    </textblocks>
  </template>
  <template src="proxy/border/red.png">
    <matches>
      <match name="Color" value="Red" />
	  <match name="Type" value="Creature" />
    </matches>
    <overlayblocks>
      <link block="redtextbox" />
      <link block="redtypeline" />
	  <link block="redpt" />
    </overlayblocks>
    <textblocks>
	  <link block="title">
	   <property name="Name" />
	  </link>
	  <link block="cost">
	   <property name="Cost" />
	  </link>
      <link block="cardtype" concentate=" - ">
        <property name="Type" />
		<property name="Subtype" />
      </link>
	  <link block="text">
	   <property name="Rules" />
	  </link>
	  <link block="PTBox">
	   <property name="PTBox" />
	  </link>
    </textblocks>
  </template>
</templates>
```

example gamedef mapping
```xml
	<proxygen definitionsrc="proxy/proxydef.xml">
	</proxygen>
```

[Table of contents](ProxyGenerator#table-of-contents)