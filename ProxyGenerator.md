Work in progress!

```xml
<?xml version="1.0" encoding="utf-8" ?>
<cardgenerator>
  <cards>
    <card id="red" filename="rcard.jpg">
      <!-- proxy image definition. id= its identifier so you can use multiple -->
      <!-- filename is what image is used as its basis -->
      <multimatch>
	<match id="firstfield" />
        <match id="secondfield" />
      </multimatch>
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
				    <xs:element name="multimatch" minOccurs="0" maxOccurs="1">
                      <xs:complexType>
                        <xs:sequence>
                          <xs:element name="match" minOccurs="1" maxOccurs="unbounded">
                            <xs:complexType>
                              <xs:attribute name="id" type="xs:string" use="required" />
                            </xs:complexType>
                          </xs:element>
                        </xs:sequence>
                      </xs:complexType>
                    </xs:element>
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

Game def mapping xsd excerpt
```xml
<xs:element name="proxygen" minOccurs="0" maxOccurs="1">
          <xs:annotation>
            <xs:documentation>
              Defines the template and field mappings for the proxy generator.
            </xs:documentation>
          </xs:annotation>
          <xs:complexType>
            <xs:sequence>
              <xs:element name="templatemapping" minOccurs="1" maxOccurs="1">
                <xs:annotation>
                  <xs:documentation>
                    Defines the template mapping.
                  </xs:documentation>
                </xs:annotation>
                <xs:complexType>
                  <xs:sequence>
                    <xs:element name="templatemap" minOccurs="1" maxOccurs="unbounded">
                      <xs:annotation>
                        <xs:documentation>
                          Defines which template will be selected.
                        </xs:documentation>
                      </xs:annotation>
                      <xs:complexType>
                        <xs:attribute name="field" type="xs:string" use="required">
                          <xs:annotation>
                            <xs:documentation>
                              The field in the game definition it will try to use to load a template.
                            </xs:documentation>
                          </xs:annotation>
                        </xs:attribute>
                      </xs:complexType>
                    </xs:element>
                  </xs:sequence>
                  <xs:attribute name="defaulttemplate" type="xs:string">
                    <xs:annotation>
                      <xs:documentation>
                        The default template to use when it cannot match the field mapping to a template.
                      </xs:documentation>
                    </xs:annotation>
                  </xs:attribute>
                  <xs:attribute name="usemultimatch" type="boolean" default="False">
                    <xs:annotation>
                      <xs:documentation>
                        Use multi field matching True or False. Defaults to False when not explicitly set.
                      </xs:documentation>
                    </xs:annotation>
                  </xs:attribute>
                </xs:complexType>
              </xs:element>
              <xs:element name="mappings" minOccurs="1" maxOccurs="1">
                <xs:annotation>
                  <xs:documentation>
                    Defines the field mappings for inserting the field data from a card into the template placeholders.
                  </xs:documentation>
                </xs:annotation>
                <xs:complexType>
                  <xs:sequence>
                    <xs:element name="mapping" minOccurs="1" maxOccurs="unbounded">
                      <xs:annotation>
                        <xs:documentation>
                          Defines the field mapping.
                        </xs:documentation>
                      </xs:annotation>
                      <xs:complexType>
                        <xs:attribute name="name" type="xs:string" use="required">
                          <xs:annotation>
                            <xs:documentation>
                              Name of the field in the gamedefinition to load the data from.
                            </xs:documentation>
                          </xs:annotation>
                        </xs:attribute>
                        <xs:attribute name="mapto" type="xs:string" use="required">
                          <xs:annotation>
                            <xs:documentation>
                              The field in template to load the data into.
                            </xs:documentation>
                          </xs:annotation>
                        </xs:attribute>
                      </xs:complexType>
                    </xs:element>
                  </xs:sequence>
                </xs:complexType>
              </xs:element>
            </xs:sequence>
            <xs:attribute name="definitionsrc" type="xs:string" use="required">
              <xs:annotation>
                <xs:documentation>
                  The relative path to the template definition for the proxy generator.
                </xs:documentation>
              </xs:annotation>
            </xs:attribute>
          </xs:complexType>
        </xs:element>
```

example gamedef mapping
```xml
	<proxygen definitionsrc="proxy/proxydef.xml">
		<templatemapping defaulttemplate="Red" usemultimatch="True">
			<templatemap field="Color" />
                        <templatemap field="Type" />
		</templatemapping>
		<mappings>
			<mapping name="Name" mapto="Name" />
			<mapping name="Rules" mapto="text" />
			<mapping name="PT Box" mapto="specialbox1" />
		</mappings>
	</proxygen>
```

Sample xml
```xml
<?xml version="1.0" encoding="utf-8" ?>
<cardgenerator>
  <cards>
    <card id="colorless" filename="proxy/ccard.jpg">
	  <multimatch>
	    <match id="firstfield" />
	  </multimatch>
      <overlays>
        <overlay filename="proxy/clpt.jpg">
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
		<section id="PTBox">
			<location x="300" y="470" />
			<text color="#000000" size="15" />
			<border color="#FFFFFF" size="2" />
		</section>
      </sections>
    </card>
  </cards>
</cardgenerator>
```