For this tutorial we will build this little game below, starting from scratch and building it step-by-step, highlighting the various features of the GX engine along the way.  
<img width="645" height="363" alt="image" src="https://github.com/user-attachments/assets/36c9ff2b-fdfe-42d1-baad-07953a49da1c" />  
If you want to try it out now press play and use the arrow keys to move and space bar to jump:  
[Open in QBJS](https://qbjs.org?src=https://raw.githubusercontent.com/boxgaming/gx/refs/heads/main/project/wiki/platformer-tutorial/part10.zip) |
[Download](https://raw.githubusercontent.com/boxgaming/gx/refs/heads/main/project/wiki/platformer-tutorial/part10.zip)

### About the Source
This sample includes all of the code needed for building the game in QB64, so you can download the project zip, export the contents and build it with QB64(PE).  Strictly speaking, the contents of the "lib" directory are only needed for building the game in QB64 as QBJS has the GX engine already included.  All of the included artwork is from opengameart.org.

# Contents
- [Part 1 - The Basics](#part-1---the-basics)
- [Part 2 - Let's Start Coding](#part-2---lets-start-coding)
- [Part 3 - Game Events & Movement](#part-3---game-events-and-movement)
- [Part 4 - Maps](#part-4---maps)
- [Part 5 - Collision Detection](#part-5---collision-detection)
- [Part 6 - Refining the Controls](#part-6---refining-the-controls)
- [Part 7 - Using the Map Maker](#part-7---using-the-map-maker)
- [Part 8 - Collision Layer](#part-8---collision-layer)
- [Part 9 - Side Scrolling](#part-9---side-scrolling)
- [Part 10 - Game Over](#part-10---game-over)

# Part 1 - The Basics
If this is your first time making a GX game it is recommended that you take a quick look at the [Basic Concepts](Basic Concepts) page to familiarize yourself with some of the key concepts of the GX engine.

### A word about coding conventions
All methods and constants in GX library are prefixed with "GX" to prevent naming collisions.  Methods are further grouped by concept.  For example, all of the methods that can interact with the scene are prefixed with "GXScene" (e.g. [GXSceneCreate](GXSceneCreate), [GXSceneX](GXSceneX), [GXSceneMove](GXSceneMove)).  A listing of the library methods can be found [here](Methods) (still a work in progress).


# Part 2 - Let's Start Coding

## Setting the Scene
For any GX project there are a couple of steps that we always need to do in order to use the library.
First, we need to include the GX engine code:
```qbasic
'$Include: 'lib/gx.bi'

'$Include: 'lib/gx.bm'
```
This will include all of the GX game data structures and methods that we will need to build our game. All of our specific game code will be added between these two include statements.

Next, we need to define our game event method. The GX engine will call this method for all events that occur in the game... more on this later.
```qbasic
'$Include: 'lib/gx.bi'

Sub GXOnGameEvent (e As GXEvent)
End Sub
'$Include: 'lib/gx.bm'
```

Now we need to create our scene with [GXSceneCreate](GXSceneCreate). This is usually the first step in the setup of our game. Let's create a new scene that is 256 pixels by 144 pixels.
```qbasic
'$Include: 'lib/gx.bi'

GXSceneCreate 256, 144

Sub GXOnGameEvent (e As GXEvent)
End Sub
'$Include: 'lib/gx.bm'
```

If you run the program at this point you will just see a small black screen.  So, let's add something there to look at...

## Adding the Player
Let's create a new entity which represents our player character with the [GXEntityCreate](GXEntityCreate) method:
```qbasic
...
GXSceneCreate 256, 144

' Create the player
Dim Shared player As Long
player = GXEntityCreate("img/character.png", 16, 20, 4)
...
```
The first argument references the spritesheet image which should be used for the entity display.  The next two arguments define the width and height of the entity, respectively, and the last argument indicates how many frames of animation to expect.  Let's look a bit more closely at the character.png to see how GX expects spritesheets to be constructed...  
<img width="409" height="392" alt="image" src="https://github.com/user-attachments/assets/298dfeff-4dcd-4fa0-9f78-57d3aed10b98" />  
As you can see from the image above, this spritesheet contains four different animation sequences with each distinct sequence placed on a separate row in the spritesheet image.  Each animation sequence has four frames of animation.

In order to see what affect this has had we need to tell GX to start handing game events and display.  We do this by calling the [GXSceneStart](GXSceneStart) method:
```qbasic
...
' Create the player
Dim Shared player As Long
player = GXEntityCreate("img/character.png", 16, 20, 4)

GXSceneStart
...
```

If you run the program now you will see our little guy in the upper left corner.  Since we haven't yet specified any position for our player entity it has defaulted to (0, 0).  We can also see that the sprite image has defaulted to the first frame of the first animation sequence.

<img width="256" height="176" alt="image" src="https://github.com/user-attachments/assets/8ef4a0ba-3aa5-4a45-afce-33bd4ca9f7c9" />

This is way too small though, let's scale it up a bit.  GX has this scaling built in for us.  We can do this by adding a call to [GXSceneScale](GXSceneScale) right after we create the scene:
```qbasic
'$Include: 'lib/gx.bi'

GXSceneCreate 256, 144
GXSceneScale 2

...
```
This will tell the engine to scale the entire scene up to two times its original size and start to give us that retro pixel art look.  While we're in there, let's also reposition the player character.  We can do this with a call to the [GXEntityPos](GXEntityPos) method:
```qbasic
...

' Create the player
Dim Shared player As Long
player = GXEntityCreate("img/character.png", 16, 20, 4)
GXEntityPos player, 120, 75

GXSceneStart
...
```
The first parameter is the handle to the player object that was returned from the call to [GXEntityCreate](GXEntityCreate).  This will be the case or all of the other GXEntity* methods.  The next two parameters specify the x and y position of the entity.  This will cause the upper left corner of the entity to be positioned at the indicated coordinates.

<img width="512" height="320" alt="image" src="https://github.com/user-attachments/assets/936eabb8-9cbb-4331-94f9-d146db6ad4d5" />

Ok, this is great and all, but a game needs to be more than a static image, next time we'll start tackling some movement and talk about game events...


