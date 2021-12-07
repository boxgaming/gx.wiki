Advance to the next animation frame in the current animation sequence for a specified entity.

## Syntax
_height%_ = **GXEntityHeight** (_entityId%_)

## Parameters
* Entity for which the animation frame will be advanced is specified by the _entityId%_ parameter.  This id is returned by the [GXEntityCreate](GXEntityCreate) function or can be accessed by its user id by the [GX](GX) function.

## Examples
_Example1_: Create an entity and advance to the next animation frame.
```vb
DIM SHARED warhog AS LONG
warhog = GXEntityCreate("img/warhog.png", 16, 16, 5)
GXEntityFrameNext warhog
```

## See Also
[[GXEntityAnimateMode]]
[[GXEntityAnimate]]
[[GXEntityCreate]]
[[GX]]