## Syntax
frame~& = **GXFrame**

## Description
Returns the current frame.  
This is a frame counter that starts when GXSceneStart is called. It is initially set to zero and is incremented on each frame.

## Examples
_Example1_: When the user presses the ESC key, wait for 180 frames and then exit the game.
```vb
'$INCLUDE: 'gx.bi'
'$INCLUDE: 'gx.bm'
```

## See Also
[GXFrameRate](GXFrameRate),
[GXSceneStart](GXSceneStart)