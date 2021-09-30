Animates a specified entity.

## Syntax
**GXEntityAnimate** _entityId%_, _sequence%_, _speed%_

## Parameters
* Entity to animate is specified by the _entityId%_ parameter.  This id is returned by the [GXEntityCreate](GXEntityCreate) function or can be accessed by its user id by the [GX](GX) function.
* The _sequence%_ parameter indicates which animation sequence should be used.
* The speed of the animation is specified by the _speed%_ parameter.  This value should be specified in frames-per-second (FPS).  Setting this value to 0 will stop the animation.

## Examples
_Example1_: Create and animate an entity.
```vb
...
CONST SEQ_IDLE 1
CONST SEQ_WALK_RIGHT 2
CONST SEQ_WALK_LEFT 3

GXSceneCreate 320, 200

DIM SHARED warhog as LONG
warhog = GXEntityCreate("img/warhog.png", 16, 16, 5)
GXEntityAnimate warhog, SEQ_IDLE, 10
...
```

## See Also
[GXEntityAnimateMode](GXEntityAnimateMode)
[GXEntityCreate](GXEntityCreate)
[GX](GX)