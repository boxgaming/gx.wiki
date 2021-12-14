## Syntax
**GXSceneUpdate**

## Description
Update the scene.
This method is called automatically when GX is managing the event/game loop. Call this method for each update event when the event/game loop is being handled externally.

## Examples
_Example1_: When embedded within a QB64 [Inform](https://www.qb64.org/inform/) GUI project, update the scene within the context of the external event loop.  
```vb
...

SUB __UI_BeforeUpdateDisplay
    GXSceneUpdate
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
[[GXSceneCreate]]
[[GXSceneEmbedded]]
[[GXSceneDraw]]
[[GXSceneStart]]
[[GXSceneStop]]