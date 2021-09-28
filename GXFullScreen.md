## Syntax
_fullscreen%_ = **GXFullScreen**  
**GXFullScreen** _fullscreen%_

## Description
Gets or sets the fullscreen status.  When set to true the scene content will stretch to fill the entire screen. 
This value is set to false by default.

## Examples
_Example1_: Get the current fullscreen status and set to true if not currently in fullscreen mode.
```vb
IF NOT GXFullScreen THEN
    GXFullScreen GX_TRUE
END IF
```

## See Also
[GXSceneCreate](GXSceneCreate)