Set the current animation frame for a specified entity.

## Syntax
**GXEntityFrameSet** _entityId%_, _seq%_, _frame%_

## Parameters
* Entity for which the animation frame will be advanced is specified by the _entityId%_ parameter.  This id is returned by the [GXEntityCreate](GXEntityCreate) function or can be accessed by its user id by the [GX](GX) function. 
* The id of the animation sequence is specified by the _seq%_ parameter. 
* The specific frame in the animation sequence is specified by the _frame%_ parameter.

## Examples
_Example1_: Create an entity and set the current animation frame.
```vb
CONST WALK = 1
CONST CHARGE = 2
CONST IDLE = 3
DIM SHARED warhog AS LONG
warhog = GXEntityCreate("img/warhog.png", 16, 16, 5)
GXEntityFrameSet warhog, WALK, 3
```

## See Also
[[GXEntityAnimateMode]]
[[GXEntityAnimate]]
[[GXEntityAnimateMode]]
[[GXEntityFrameSet]]
[[GXEntityCreate]]
[[GX]]