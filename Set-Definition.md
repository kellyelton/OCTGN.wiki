Set Definitions are simply xml files that define cards in a specific set of a game.

# File Structure

     + set.xml (Must be named exactly this)
     + cards (Not required. You may include card images in a set, but it is prefered to use [Card Packages](Card package) so your definition isn't to large to download)
     | + cardGuid.png (Unique GUID of a card.
     |
     + decks (If you would like to include any decks with your set, put them here)
     | + deck.o8d
     + markers (If any markers come with your set, you could put them here)

We will refer to this package as `SetPackage1`. Once you are complete with `SetPackage1`, you will need to include it into your [o8g](Game Definition). This is the strucure to do so.

     + definition.xml
     + Sets 
     | + `SetPackage1` Guid (aka 8384b250-da8b-43cb-aa60-9605a3cc18f8)
       | + set.xml
       | + cards
         | + cardGuid.png (Unique GUID of a card.
       | + decks (If you would like to include any decks with your set, put them here)
         | + deck.o8d
       | + markers (If any markers come with your set, you could put them here)


Package contents

The package relationships are:
(required - only one) The XML set description, whose type is http://schemas.octgn.org/set/definition .
(optionnal) Some deck files, whose type is http://schemas.octgn.org/set/deck .