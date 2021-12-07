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
