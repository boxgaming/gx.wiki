## Syntax
GXSceneStart

## Description
Start the game loop.  

## Examples
_Example1_: Create a scene and start the game loop.  The game loop will exit when the user presses the ESC key.
Once the game loop completes print a message and exit.
```vb
'$include: 'gx.bi'

GXSceneCreate 320, 200
GXSceneStart
PRINT "Game Over"

SUB GXOnGameEvent (e AS GXEvent)
    SELECT CASE e.event
        CASE GXEVENT_UPDATE
            IF GXKeyDown(GXKEY_ESC) THEN GXSceneStop
    END SELECT
END SUB

'$include: 'gx.bm'
```

## See Also
[GXSceneCreate](GXSceneCreate),
[GXSceneDraw](GXSceneDraw),
[GXSceneResize](GXSceneResize), 
[GXSceneStart](GXSceneStart),
[GXSceneStop](GXSceneStop)