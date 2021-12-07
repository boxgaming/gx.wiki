Returns the horizontal (x) position of the specified entity.

## Syntax
_x%_ = **GXEntityX** (_entityId%_)

## Parameters
* Entity for which the x position will be returned is specified by the _entityId%_ parameter.  This id is returned by the [[GXEntityCreate]] function or can be accessed by its user id by the [[GX]] function.

## Examples
_Example1_: Return the x position of the entity.
```vb
x% = GXEntityX(warhog)
```

## See Also
[[GXEntityCreate]]
[[GX]]