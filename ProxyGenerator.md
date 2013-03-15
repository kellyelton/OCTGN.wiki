Work in progress!

```xml
<?xml version="1.0" encoding="utf-8" ?>
<cardgenerator>
  <cards>
    <card id="red" filename="rcard.jpg">
      <!-- proxy image definition. id= its identifier so you can use multiple -->
      <!-- filename is what image is used as its basis -->
      <overlays><!-- here you put your various other images for making composite images. No limit on images to overlay -->
        <!-- overlays are optional -->
        <overlay filename="rpt.jpg"><!-- filename of the image to place in the image -->
          <location x="272" y="461" /><!-- the x, y position of the image to be placed -->
        </overlay>
      </overlays>
      <sections><!-- various text sections to be place on the image after composition. No limit on text sections -->
        <section id="title"><!-- id= identifier to match up values to the right position -->
          <location x="50" y="34" /><!-- x,y placing of the text -->
          <text color="#000000" size="15" /><!-- color= html color to be used size= em size of the text -->
          <border color="#FFFFFF" size="2" /><!-- color= html color for adding a border to the text size= em size of the border. Optional -->
        </section>
        <section id="text">
          <location x="50" y="330" />
          <text color="#000000" size="15" />
          <border color="#FFFFFF" size="2" />
          <block height="150" width="300" /><!-- block is used for the height and width of the area to apply text wrapping. Optional -->
        </section>
      </sections>
    </card>
  </cards>
</cardgenerator>
```


preliminary xsd:
```xml
<?xml version="1.0" encoding="utf-8"?>
<xs:schema id="cardgenerator" xmlns="" xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
  <xs:element name="location">
    <xs:complexType>
      <xs:attribute name="x" type="xs:integer" default="0" />
      <xs:attribute name="y" type="xs:integer" default="0" />
    </xs:complexType>
  </xs:element>
  <xs:element name="cardgenerator" msdata:IsDataSet="true" msdata:UseCurrentLocale="true">
    <xs:complexType>
      <xs:choice minOccurs="0" maxOccurs="unbounded">
        <xs:element ref="location" />
        <xs:element name="cards">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="card" minOccurs="1" maxOccurs="unbounded">
                <xs:complexType>
                  <xs:sequence>
                    <xs:element name="overlays" minOccurs="0" maxOccurs="1">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element name="overlay" minOccurs="0" maxOccurs="unbounded">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element ref="location" minOccurs="1" maxOccurs="1" />
                              </xs:sequence>
                              <xs:attribute name="filename" type="xs:string" use="required" />
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                    <xs:element name="sections" minOccurs="1" maxOccurs="1">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element name="section" minOccurs="1" maxOccurs="unbounded">
                            <xs:complexType>
                              <xs:sequence>
                                <xs:element ref="location" minOccurs="1" maxOccurs="1" />
                                <xs:element name="text" minOccurs="1" maxOccurs="1">
                                  <xs:complexType>
                                    <xs:attribute name="color" type="xs:string" default="#FFFFFF" />
                                    <xs:attribute name="size" type="xs:integer" default="10" />
                                  </xs:complexType>
                                </xs:element>
                                <xs:element name="border" minOccurs="0" maxOccurs="1">
                                  <xs:complexType>
                                    <xs:attribute name="color" type="xs:string" default="#FFFFFF" />
                                    <xs:attribute name="size" type="xs:integer" default="10" />
                                  </xs:complexType>
                                </xs:element>
                                <xs:element name="block" minOccurs="0" maxOccurs="1">
                                  <xs:complexType>
                                    <xs:attribute name="height" type="xs:integer" default="50" />
                                    <xs:attribute name="width" type="xs:integer" default="100" />
                                  </xs:complexType>
                                </xs:element>
                              </xs:sequence>
                              <xs:attribute name="id" type="xs:string" use="required" />
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
                  </xs:sequence>
                  <xs:attribute name="id" type="xs:string" use="required" />
                  <xs:attribute name="filename" type="xs:string" use="required" />
                </xs:complexType>
              </xs:element>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:choice>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

Sample xml
```xml
<?xml version="1.0" encoding="utf-8" ?>
<cardgenerator>
  <cards>
    <card id="red" filename="rcard.jpg">
      <overlays>
        <overlay filename="rpt.jpg">
          <location x="272" y="461" />
        </overlay>
      </overlays>
      <sections>
        <section id="title">
          <location x="50" y="34" />
          <text color="#000000" size="15" />
          <border color="#FFFFFF" size="2" />
        </section>
        <section id="symbols">
          <location x="295" y="34" />
          <text color="#000000" size="15" />
          <border color="#FFFFFF" size="2" />
        </section>
        <section id="bottom">
          <location x="50" y="300" />
          <text color="#000000" size="15" />
          <border color="#FFFFFF" size="2" />
        </section>
        <section id="artist">
          <location x="50" y="480" />
          <text color="#000000" size="15" />
          <border color="#FFFFFF" size="2" />
        </section>
        <section id="copyright">
          <location x="200" y="480" />
          <text color="#000000" size="15" />
          <border color="#FFFFFF" size="2" />
        </section>
        <section id="text">
          <location x="50" y="330" />
          <text color="#000000" size="15" />
          <border color="#FFFFFF" size="2" />
          <block height="150" width="300" />
        </section>
        <section id="flavor">
          <location x="50" y="425" />
          <text color="#000000" size="15" />
          <border color="#FFFFFF" size="2" />
          <block height="150" width="300" />
        </section>
      </sections>
    </card>
  </cards>
</cardgenerator>
```