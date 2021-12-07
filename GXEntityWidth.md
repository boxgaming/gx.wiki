Returns the width of the specified entity.

## Syntax
_height%_ = **GXEntityWidth** (_entityId%_)

## Parameters
* Entity for which the width will be returned is specified by the _entityId%_ parameter.  This id is returned by the [[GXEntityCreate]] function or can be accessed by its user id by the [[GX]] function.

## Examples
_Example1_: Return the width of the entity.
```vb
width% = GXEntityHeight(warhog)
```

## See Also
[[GXEntityCreate]]
[[GX]]