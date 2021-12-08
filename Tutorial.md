## Let's Make a Game!
This tutorial will walk you step by step through the basics of creating a game in GX!  If you haven't already downloaded the latest version of GX, check out the [[Getting Started]] page.  To prepare for this tutorial, create a new folder for your game in the projects folder where you installed GX.  Name it something creative like "tutorial1".  Then fire up QB64!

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
Now we need to create our scene with [[GXSceneCreate]].  This is usually the first step in the setup of our game.  Let's create a new scene that is 320 pixels by 180 pixels.
```vb
'$Include: '../../gx/gx.bi'
GXSceneCreate 320, 180

Sub GXOnGameEvent (e As GXEvent)
End Sub
'$Include: '../../gx/gx.bm'
```
Ok, so we have our scene created, now let's put something in there to look at.  How about a little player character?  That's a great suggestion, let's create a new little player guy using a spritesheet asset from the overworld sample using the [[GXEntityCreate]] function:
```vb
'$Include: '../../gx/gx.bi'
GXSceneCreate 320, 180
Dim player As Long
player = GXEntityCreate("../../samples/overworld/img/character.png", 16, 20, 4)

Sub GXOnGameEvent (e As GXEvent)
End Sub
'$Include: '../../gx/gx.bm'
```
The first parameter specifies the spritesheet to use for the entity image.  In this case we are using the character.png file:  
<img src="https://github.com/boxgaming/gx/raw/main/samples/overworld/img/character.png" width="128" height="160"/>  
The next two parameters define the size of the entity.  In this case our character is 16 pixels wide and 20 pixels tall.  As we can see from the spritesheet each animation sequence for the character has four frames of animation.  This is passed in as the final parameter to our [[GXEntityCreate]] function.

### First Run
We're almost ready to run our game.  Let's add a call to [[GXSceneStart]] to start the game loop.  (If you haven't saved your .bas file now would be a good time to do so.)  Then press F5 to compile and run the game.  This will launch a new window with our game running:  
![](https://github.com/boxgaming/gx/raw/main/project/wiki/tutorial-01.png)  
Ok, so not much to see here yet, but we have our 320x180 scene with our little player guy.  Since we haven't given him any positioning yet he has defaulted to (0,0) which is the same as our default scene location, so he is appearing in the upper left corner.  We haven't added any event handling yet, so we'll just have to end the game by clicking the close window button.

Also, it's pretty small.  Kind of hard to see that little guy.  Let's make it bigger so we can see it better.  We'll add a call to the [[GXSceneScale]] method to scale the display up to a larger size.  Let's also change the starting position of our little guy to a more interesting location with [[GXEntityPos]] and make him face forward by changing the current animation frame with [[GXEntityFrameSet]].
```vb
'$Include: '../../gx/gx.bi'
GXSceneCreate 320, 180
GXSceneScale 2
Dim player As Long
player = GXEntityCreate("../../samples/overworld/img/character.png", 16, 20, 4)
GXEntityPos player, 150, 80
GXEntityFrameSet player, 3, 1

GXSceneStart

Sub GXOnGameEvent (e As GXEvent)
End Sub
'$Include: '../../gx/gx.bm'
```
![](https://github.com/boxgaming/gx/raw/main/project/wiki/tutorial-02.png)  
Sweet, so now our little player character is facing forward and more or less centered on the screen.  And we can see everything a little better at 2X scale.  You can experiment when setting different scaling to get the size you like best.  If you'd like the game to run in full screen mode then replace the call to [[GXSceneScale]] with a call to [[GXFullScreen]]:
```vb
GXFullScreen GX_TRUE
```

### Making it Interactive
It's not really a game unless we can interact with it, right?  So let's look at handling some events.  We'll start simple and provide a way to exit the game when the user presses the Escape key.  To do this we will need to add some logic to handle the UPDATE event in our GXOnGameEvent method.  Add the following to the GXOnGameEvent method:
```vb
...
Sub GXOnGameEvent (e As GXEvent)
    Select Case e.event
        Case GXEVENT_UPDATE:
            If GXKeyDown(GXKEY_ESC) Then GXSceneStop
    End Select
End Sub
```
The example here is using a Select statement so we can expand this to handle multiple events that the engine will be sending our game.  The UPDATE event is fired at the beginning of every frame of the game loop.  This allows us to do things like detect player input and move non-player characters in the game. Now when we run the application we can see that if we press the Escape key that we see the standard QBasic end of program message:
![](https://github.com/boxgaming/gx/raw/main/project/wiki/tutorial-03.png)  
If you wish to have the game exit immediately after the scene stops add a call to the [System](http://www.qb64.org/wiki/SYSTEM) method:
```vb
...
GXSceneStart
System
...
```