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

# set.xml

For an example on how to write a `set.xml`, check out the [Dominoes set.xml](https://github.com/kellyelton/dominoes/blob/master/dominoes.o8s/cards.xml)

The root element of a `set.xml` is the `set` element. These are the attributes(all are required)
* `name` - Name of the set. Can be whatever you like
* `id` - [GUID](http://www.guidgenerator.com/online-guid-generator.aspx) of the set. Must not be the same as any other set or any other game.
* `gameId` - [GUID](http://www.guidgenerator.com/online-guid-generator.aspx) of the game this set belongs to.
* `gameVersion` - Minimum version of your game definition required to use this set.
* `version` - Version of this set.

Inside of that you are allowed `cards` lists. A `cards` list looks like this

```xml
  <cards>
    <card id="50d634aa-9aed-4583-81d6-c3097c090271" name="0 | 0"></card>
    <card id="92abea24-1caa-49ee-bfbf-f696d64b20d3" name="0 | 1"></card>
  <cards>
```

Inside of a `cards` list are `card`'s. These are the attributes for a `card`(all are required)
* `id` - [GUID](http://www.guidgenerator.com/online-guid-generator.aspx) of the card. Must not be the same as any other `card`.
* `name` - Name of the card. Can be anything you like.

Inside of a `card` element, you can have `property`'s. Here are the required attributes for a `property`
* `name` - Name of the property. Must have already been defined in the [Game Definition](Game Definition)
* `value` - Value of the property. Can be almost anything you like.
