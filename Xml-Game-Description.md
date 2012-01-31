The game description is expressed in XML. The corresponding XML schema definition is available here: [[game.xsd]]

# File Structure

* Scripts Declaration
* Card Definition
* Table Definition
* Player Definition
* Shared Objects Definition
* Deck Definition
* Shared Deck Definition


# Scripts Declaration

One can load several Python files. Function that are declared inside those files can then be used by game actions (see Action Definition).

Scripts are referenced inside a <scripts> tag, which contains a collection of <script> tags. Each tag has the following attributes:

* src (The id of the relationship defined in game.xml.rels pointing to the Python script file.)

A relationship to a Python script should have the http://schemas.octgn.org/script type. Here's an example of a correct relationship:

        <Relationship Target="/scripts/actions.py" Id="r10" Type="http://schemas.octgn.org/script" />


# Card Definition

The <card> tag defines the appearance and content fields of the game cards. The following attributes are available:

* back (An image resource for the card back)
* front (An image resource for the default card front)
* width (The width in mm of the card)
* height (The height in mm of the card)
* cornerRadius (The rounded corners radius of the card, in mm. Optional and defaults to 0 - square corners)
