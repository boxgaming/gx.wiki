## Syntax
_sceneRows%_ = **GXSceneRows**

## Description
Returns the number of tile rows that can be displayed within the scene.  
This value will be zero unless a tiled map has been created or loaded.

## Examples
_Example1_: Get the number of tile rows in the scene. 
```vb
DIM sceneRows AS INTEGER
sceneRows = GXSceneRows
```

## See Also
[GXScenePos](GXScenePos),
[GXSceneMove](GXSceneMove),
[GXSceneX](GXSceneX), 
[GXSceneY](GXSceneY),
[GXSceneWidth](GXSceneWidth),
[GXSceneHeight](GXSceneHeight)