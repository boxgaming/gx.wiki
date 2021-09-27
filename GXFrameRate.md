## Syntax
_frameRate%_ = **GXFrameRate**  
**GXFrameRate** _frameRate%_

## Description
Gets or sets the current frame rate (expressed in frames-per-second or FPS).  
The default value for the frame rate is 60.

## Examples
_Example1_: Get the current frame rate and then set it to a new value.
```vb
'$INCLUDE: 'gx.bi'

' Save the current frame rate
DIM oldFPS AS INTEGER
oldFPS = GXFrameRate

'Set the new frame rate to 90 FPS
GXFrameRate 90

'$INCLUDE: 'gx.bm'
```

## See Also
[GXFrame](GXFrame)