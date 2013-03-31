This xml 

## XML Structure
  1. [`<scripts>`] ()
  2. [`<fonts>`] ()
  3. [`<proxygen>`] ()
  4. [`<documents>`] ()
  5. [`<globalvariables>`] ()
  6. [`<card>`] ()
  7. [`<table>`] ()
  8. [`<player>`] ()
  9. [`<shared>`] ()
  10. [`<deck>`] ()
  11. [`<sharedDeck>`] ()

##  1. `<scripts>`
##  2. `<fonts>`
You can add up to two custom fonts to include with your game definition. One font affects the context menu (right click menu) the other will affect the chat window.  The fonts must be included in your game definition, and cannot simply reference fonts already installed on a user's computer. Both fonts need to be TrueType (file extension is .ttf). Both fonts can be named anything you want. Preferably they should keep the original filename. In order for the game to see these fonts you must do the following.

```xml
  <fonts>
    <font src="/fonts/Western-Regular.ttf" size="11" target="context" />
    <font src="/fonts/Western-Regular.ttf" size="11" target="chat" />
  </fonts>
```

##  3. `<proxygen>`
See [proxy Generator] (proxyGenerator)
##  4. `<documents>`
The Game Definition can define plain text documents to serve various functions in-game, such as "Game Rulebook" and/or "Game Help".  These are specialized buttons that appears under the "Help" tab of the in-game ribbon.

For each button, you MUST define the label name, icon image, and source path.  The XML tags look like this:

```xml
    <documents>
        <document name="{Label}" icon="icon/mypic.jpg" src="documents/thedoc.txt" />
        <document name="document name2" icon="icon/mypic2.jpg" src="documents/thedoc2.txt" />
    </documents> 
```

##  5. `<globalvariables>`
##  6. `<card>`
##  7. `<table>`
##  8. `<player>`
##  9. `<shared>`
##  10. `<deck>`
##  11. `<sharedDeck>`