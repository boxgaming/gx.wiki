## Syntax
_embedded%_ = **GXSceneEmbedded**  
**GXSceneEmbedded** _embedded%_

## Description
Gets or sets the embedded flag for the scene.  The embedded flag should be set to true when the game loop is being managed manually or by an external framework (e.g. QB64 Inform). This value is set to false by default.

## Examples
_Example1_: Get the current embedded status and set to true if not embedded.
```vb
IF NOT GXSceneEmbedded THEN
    GXSceneEmbedded GX_TRUE
END IF
```

## See Also
[GXSceneCreate](GXSceneCreate)