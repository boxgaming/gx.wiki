Move the specified entity relative to its current position.

## Syntax
**GXEntityMove** _entityId%_, _dx%_, _dy%_

## Parameters
* Entity for which the animation frame will be advanced is specified by the _entityId%_ parameter.  This id is returned by the [GXEntityCreate](GXEntityCreate) function or can be accessed by its user id by the [GX](GX) function. 
* The number of pixels to move the entity horizontally from is current position is specified by the _dx%_ parameter. A positive value will move the entity to the right.  A negative value will move the entity to the left.
* The number of pixels to move the entity vertically from is current position is specified by the _dy%_ parameter. A positive value will move the entity down.  A negative value will move the entity up.

## Examples
_Example1_: Move the entity to the right 3 pixels and up 5 pixels from its current position.
```vb
GXEntityMove warhog, 3, -5
```

## See Also
[[GXEntityCreate]]
[[GXEntityPos]]
[[GXEntityX]]
[[GXEntityY]]
[[GX]]