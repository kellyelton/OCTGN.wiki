The game description is expressed in XML. The corresponding XML schema definition is available here: [[game.xsd]]

# File Structure

* Scripts Declaration
* Card Definition
* Table Definition
* Player Definition
* Shared Objects Definition
* Deck Definition
* Shared Deck Definition

# Player Definition

The tag defines the Hand, Counters and Groups available to each individual player. 
For details on Counter definitions, consult the Counter Definition article.
The details on the Hand and Group definitions are explained in the Group Definition article.
It also accepts the following attribute:

* summary which describes the key indicators displayed inside the player tabs. Text is free, but {#name} placeholders are replaced by either the card count or the counter value of the corresponding object. E.g. for the classic MtG game, {#Life}/{#Hand} would display 20/7 (if the Life counter and the Hand group are defined).

# Shared Objects Definitions

The <shared> tag defines common elements all players share among each other. It contains Counter Definitions and Group Definitions.

# Deck Definition

The <deck> tag defines the deck format. It consists of one or more <section> child-tags that structure the deck into multiple parts like "Main Deck" and "Side Deck". The <section> tags require the following attributes:

* name (The name of the deck section.)
* group (The name of the group into which the sections should be moved when a deck is loaded.)

# Shared Deck Definition

The <sharedDeck> tag uses exactly the same format as the <deck> tag.
