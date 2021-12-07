Returns the height of the specified entity.

## Syntax
_height%_ = **GXEntityHeight** (_entityId%_)

## Parameters
* Entity for which the animation frame will be advanced is specified by the _entityId%_ parameter.  This id is returned by the [GXEntityCreate](GXEntityCreate) function or can be accessed by its user id by the [GX](GX) function.

## Examples
_Example1_: Return the height of the entity.
```vb
height% = GXEntityHeight(warhog)
```

## See Also
[[GXEntityCreate]]
[[GX]]