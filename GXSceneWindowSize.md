## Syntax
**GXSceneWindowSize** _width%_, _height%_

## Description
Scale the scene to the specified window size.

_**NOTE**: This method is called automatically by the engine when GX is managing the game loop._

## Examples
_Example1_: Scale the scene to the current window size on a resize event.  
```vb
GXSceneWindowSize _RESIZEWIDTH, _RESIZEHEIGHT
```

## See Also
[GXSceneCreate](GXSceneCreate),
[GXSceneConstrain](GXSceneConstrain),
[GXSceneDraw](GXSceneDraw),
[GXSceneResize](GXSceneResize),
[GXSceneScale](GXSceneScale),
[GXSceneStart](GXSceneStart),
[GXSceneStop](GXSceneStop)