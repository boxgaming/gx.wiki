Position the entity at the specified x and y pixel coordinates.

## Syntax
**GXEntityPos** _entityId%_, _dx%_, _dy%_

## Parameters
* Entity to position is specified by the _entityId%_ parameter.  This id is returned by the [[GXEntityCreate]] function or can be accessed by its user id by the [[GX]] function. 
* The horizontal pixel position is specified by the _x%_ parameter.
* The vertical position is specified by the _y%_ parameter.

## Examples
_Example1_: Position the entity at pixel coordinate (100, 75).
```vb
GXEntityPos warhog, 100, 75
```

## See Also
[[GXEntityCreate]]
[[GXEntityMove]]
[[GXEntityX]]
[[GXEntityY]]
[[GX]]