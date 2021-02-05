## Syntax
_sceneColumns%_ = **GXSceneColumns**

## Description
Returns the number of tile columns that can be displayed within the scene.  
This value will be zero unless a tiled map has been created or loaded.

## Examples
_Example1_: Get the number of tile columns in the scene. 
```vb
'$INCLUDE: 'gx.bi'

DIM sceneCols AS INTEGER
sceneCols = GXSceneColumns

'$INCLUDE: 'gx.bm'
```

## See Also
[GXScenePos](GXScenePos),
[GXSceneMove](GXSceneMove),
[GXSceneX](GXSceneX), 
[GXSceneY](GXSceneY),
[GXSceneWidth](GXSceneWidth),
[GXSceneHeight](GXSceneHeight),
[GXSceneRows](GXSceneRows)