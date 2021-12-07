## Let's Make a Game!
This tutorial will walk you step by step through the basics of creating a game in GX!  To get started, create a new folder for your game in the projects folder where you installed GX.  Let's name it "tutorial".  Then fire up QB64!

### GX Setup
First, we need to include the GX engine code:
```vb
'$Include: '../../gx/gx.bi'

'$Include: '../../gx/gx.bm'
```
This will include all of the GX game data structures and methods that we will need to build our game.  All of our specific game code will be added between these two include statements.

Next, we need to define our game event method.  The GX engine will call this method for all events that occur in the game... more on this later.
```vb
'$Include: '../../gx/gx.bi'

Sub GXOnGameEvent (e As GXEvent)
End Sub
'$Include: '../../gx/gx.bm'
```
### Setting the Scene
Now we need to create our scene with [[GXSceneCreate]].  This is usually the first step in the setup of our game.  Let's create a new scene that is 320 pixels by 200 pixels.
```vb
'$Include: '../../gx/gx.bi'

GXSceneCreate 320, 200

Sub GXOnGameEvent (e As GXEvent)
End Sub
'$Include: '../../gx/gx.bm'
```
Ok, so we have our scene created, now let's put something in there to look at.  How about a little player character?  That's a great suggestion, let's create a new little player guy using a spritesheet asset from the overworld sample using the [[GXEntityCreate]] function:
```vb
'$Include: '../../gx/gx.bi'

GXSceneCreate 320, 200
Dim player As Long
player = GXEntityCreate("../../samples/overworld/img/character.png", 16, 20, 4)

Sub GXOnGameEvent (e As GXEvent)
End Sub
'$Include: '../../gx/gx.bm'
```
The first parameter specifies the spritesheet to use for the entity image.  In this case we are using the character.png file:  
<img src="https://github.com/boxgaming/gx/raw/main/samples/overworld/img/character.png" width="128" height="160"/>  
The next two parameters define the size of the entity.  In this case our character is 16 pixels wide and 20 pixels tall.  As we can see from the spritesheet each animation sequence for the character has four frames of animation.  This is passed in as the final parameter to our [[GXEntityCreate]] function.