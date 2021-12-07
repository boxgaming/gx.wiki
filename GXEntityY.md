Returns the vertical (y) position of the specified entity.

## Syntax
_y%_ = **GXEntityY** (_entityId%_)

## Parameters
* Entity for which the y position will be returned is specified by the _entityId%_ parameter.  This id is returned by the [[GXEntityCreate]] function or can be accessed by its user id by the [[GX]] function.

## Examples
_Example1_: Return the y position of the entity.
```vb
y% = GXEntityY(warhog)
```

## See Also
[[GXEntityCreate]]
[[GXEntityX]]
[[GXEntityY]]
[[GXEntityPos]]
[[GXEntityMove]]
[[GX]]