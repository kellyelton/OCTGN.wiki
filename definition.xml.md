This xml 

## XML Structure
  1. <a href="#scripts">`<scripts>`</a>
  2. <a href="#fonts">`<fonts>`</a>
  3. <a href="#proxygen">`<proxygen>`</a>
  4. <a href="#documents">`<documents>`</a>
  5. <a href="#globalvariables">`<globalvariables>`</a>
  6. <a href="#card">`<card>`</a>
  7. <a href="#table">`<table>`</a>
  8. <a href="#player">`<player>`</a>
  9. <a href="#shared">`<shared>`</a>
  10. <a href="#deck">`<deck>`</a>
  11. <a href="#shareddeck">`<sharedDeck>`</a>

##  1. <a name="scripts">`<scripts>`</a>
##  2. <a name="fonts">`<fonts>`</a>
You can add up to two custom fonts to include with your game definition. One font affects the context menu (right click menu) the other will affect the chat window.  The fonts must be included in your game definition, and cannot simply reference fonts already installed on a user's computer. Both fonts need to be TrueType (file extension is .ttf). Both fonts can be named anything you want. Preferably they should keep the original filename. In order for the game to see these fonts you must do the following.

```xml
  <fonts>
    <font src="/fonts/Western-Regular.ttf" size="11" target="context" />
    <font src="/fonts/Western-Regular.ttf" size="11" target="chat" />
  </fonts>
```

##  3. <a name="proxygen">`<proxygen>`</a>
See [proxy Generator] (proxyGenerator)
##  4. <a name="documents">`<documents>`</a>
The Game Definition can define plain text documents to serve various functions in-game, such as "Game Rulebook" and/or "Game Help".  These are specialized buttons that appears under the "Help" tab of the in-game ribbon.

For each button, you MUST define the label name, icon image, and source path.  The XML tags look like this:

```xml
    <documents>
        <document name="{Label}" icon="icon/mypic.jpg" src="documents/thedoc.txt" />
        <document name="document name2" icon="icon/mypic2.jpg" src="documents/thedoc2.txt" />
    </documents> 
```

##  5. <a name="globalvariables">`<globalvariables>`</a>
##  6. <a name="card">`<card>`</a>
##  7. <a name="table">`<table>`</a>
##  8. <a name="player">`<player>`</a>
##  9. <a name="shared">`<shared>`</a>
##  10. <a name="deck">`<deck>`</a>
##  11. <a name="shareddeck">`<sharedDeck>`</a>