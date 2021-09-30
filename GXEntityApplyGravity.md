Gets or sets the "apply gravity" mode of a specified entity.

## Syntax
**GXEntityApplyGravity** _entityId%_, _gravityFlag%_  
  
_gravityFlag%_ = **GXEntityApplyGravity**(_entityId%_)

## Description
When set to true the GX engine will apply the current gravity rules to the specified entity.  
The entity is identified by the _entityId%_ parameter.  This id is returned by the [GXEntityCreate](GXEntityCreate) function or can be looked up by the [GX](GX) function.

## Examples
_Example1_: Create an entity and tell GX to apply gravity.
```vb
DIM SHARED warhog AS LONG
warhog = GXEntityCreate("img/warhog.png", 16, 16, 5)
GXEntityApplyGravity warhog, GX_TRUE
```

## See Also
[GXEntityCreate](GXEntityCreate)
[GX](GX)