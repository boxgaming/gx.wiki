Stops animation of the current animation sequence.

## Syntax
**GXEntityAnimateStop** _entityId%_

## Parameters
* Entity to animate is specified by the _entityId%_ parameter.  This id is returned by the [GXEntityCreate](GXEntityCreate) function or can be accessed by its user id by the [GX](GX) function.

## Examples
_Example1_: Create and animate an entity.
```vb
CONST SEQ_IDLE 1
CONST SEQ_WALK_RIGHT 2
CONST SEQ_WALK_LEFT 3

GXSceneCreate 320, 200

DIM SHARED warhog AS LONG
warhog = GXEntityCreate("img/warhog.png", 16, 16, 5)
GXEntityAnimate warhog, SEQ_IDLE, 10
```

## See Also
[GXEntityAnimateMode](GXEntityAnimateMode)
[GXEntityCreate](GXEntityCreate)
[GX](GX)