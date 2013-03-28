**Documentation is in the process of being written.**
**So not complete yet.**

The proxy generator.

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

Currently <block> elements have a few attributes of which most are mandatory and some are optional depending on the type of block defined.  
Attributes:  
1. **type** Mandatory attribute. This defines what sort of block it is. Can only be set to _overlay_ or _text_. Overlay blocks are used for constructing an image made of various parts. And the text blocks are used to define where on the image you want text to appear.  
2. **id** Mandatory attribute. This is the id to be used for linking it in various templates. Has be be a unique id not used in any other blocks.  
3. **src** Optional attribute. This is only used if type is set to overlay. It should contain a relative path to the image file you want to use in constructing the card.  

<block> elements can have various sub elements defining where they should be placed and for text blocks you can also define the text color, a rectangle to be used with word wrap and a border to be drawn around the text in a different color to improve readability.  

The elements are:  
1. **location** Mandatory element. Where the block should be placed.  
2. **text** Optional element. What color the text should be and what font size.  
3. **border** Optional element. Draw a border around the text with a specified color and thickness.   
4. **wordwrap** Optional element. Define a rectangle of a specified height and width to apply word wrapping in.  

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


preliminary xsd:
```xml
<?xml version="1.0" encoding="utf-8"?>
<xs:schema id="templates" xmlns="" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
  <xs:element name="link">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="property" minOccurs="0" maxOccurs="unbounded">
          <xs:complexType>
            <xs:attribute name="name" type="xs:string" use="required" />
          </xs:complexType>
        </xs:element>
      </xs:sequence>
      <xs:attribute name="block" type="xs:string" />
      <xs:attribute name="concentate" type="xs:string" />
    </xs:complexType>
  </xs:element>
  <xs:element name="templates" msdata:IsDataSet="true" msdata:UseCurrentLocale="true">
    <xs:complexType>
      <xs:choice minOccurs="0" maxOccurs="unbounded">
        <xs:element ref="link" />
        <xs:element name="blocks">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="block" minOccurs="0" maxOccurs="unbounded">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element name="location" minOccurs="1" maxOccurs="1">
                      <xs:complexType>
                        <xs:attribute name="x" type="xs:string" use="required" />
                        <xs:attribute name="y" type="xs:string" use="required" />
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="text" minOccurs="0" maxOccurs="1">
                      <xs:complexType>
                        <xs:attribute name="color" type="xs:string" use="required" />
                        <xs:attribute name="size" type="xs:string" use="required" />
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="border" minOccurs="0" maxOccurs="1">
                      <xs:complexType>
                        <xs:attribute name="color" type="xs:string" use="required" />
                        <xs:attribute name="size" type="xs:string" use="required" />
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="wordwrap" minOccurs="0" maxOccurs="1">
                      <xs:complexType>
                        <xs:attribute name="height" type="xs:string" use="required" />
                        <xs:attribute name="width" type="xs:string" use="required" />
                      </xs:complexType>
                    </xs:element>
                  </xs:sequence>
                  <xs:attribute name="type" type="xs:string" use="required" />
                  <xs:attribute name="id" type="xs:string" use="required" />
                  <xs:attribute name="src" type="xs:string" />
                </xs:complexType>
              </xs:element>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
        <xs:element name="template">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="matches" minOccurs="1" maxOccurs="1">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element name="match" minOccurs="1" maxOccurs="unbounded">
                      <xs:complexType>
                        <xs:attribute name="name" type="xs:string" use="required" />
                        <xs:attribute name="value" type="xs:string" use="required" />
                      </xs:complexType>
                    </xs:element>
                  </xs:sequence>
                </xs:complexType>
              </xs:element>
              <xs:element name="overlayblocks" minOccurs="0" maxOccurs="1">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element ref="link" minOccurs="1" maxOccurs="unbounded" />
                  </xs:sequence>
                </xs:complexType>
              </xs:element>
              <xs:element name="textblocks" minOccurs="0" maxOccurs="1">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element ref="link" minOccurs="1" maxOccurs="unbounded" />
                  </xs:sequence>
                </xs:complexType>
              </xs:element>
            </xs:sequence>
            <xs:attribute name="src" type="xs:string" use="required" />
            <xs:attribute name="default" type="xs:string" default="False" />
          </xs:complexType>
        </xs:element>
      </xs:choice>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

example gamedef mapping
```xml
	<proxygen definitionsrc="proxy/proxydef.xml">
	</proxygen>
```