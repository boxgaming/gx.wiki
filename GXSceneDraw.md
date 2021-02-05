## Syntax
**GXSceneDraw**

## Description
Draw the scene.  
This method is called automatically when GX is managing the event/game loop. Call this method for each page draw event when the event/game loop is being handled externally.

## Examples
_Example1_: When embedded within a QB64 Inform UI project, draw the scene within the context of the external event loop.  
TODO: complete this example
```
'$INCLUDE: 'gx.bi'
...

SUB __UI_BeforeUpdateDisplay
    GXSceneDraw
END SUB

...

SUB GXOnGameEvent (e AS GXEvent)
    IF e.event = GXEVENT_PAINTBEFORE THEN BeginDraw PictureBox1
    IF e.event = GXEVENT_PAINTAFTER THEN EndDraw PictureBox1
END SUB

...
```

## See Also
[GXSceneCreate](GXSceneCreate), 
[GXSceneResize](GXSceneResize), 
[GXSceneStart](GXSceneStart),
[GXSceneStop](GXSceneStop)