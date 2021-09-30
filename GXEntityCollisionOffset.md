Sets the collision offset for a specified entity.  By default the collision rectangle is set to the border of the entity as defined by its height and width.  A smaller or larger area can be defined for collision detection with this method.

## Syntax
**GXEntityCollisionOffset** _entityId%_, _left%_, _top%_, _right%_, _bottom%_

## Parameters
* The _imageFilename%_ parameter indicates the path to the spritesheet image which will contain the animation sequences for the entity.
* The _width%_ and _height%_ parameters define the size of a single animation frame for the entity.
* The total number of animation frames, which will correspond to the number of rows of images in the spritesheet should indicated with the _sequenceFrames%_ parameter.
* The _uid%_ parameter allows the application to specify a 10-character STRING identifier for the entity.  This value can be used to lookup the entity's id with the [GX](GX) function.  This uid must be unique across all objects created in GX.

## Examples
_Example1_: Create and animate an entity.  This example uses the FUNCTION version of GXCreateEntity in which the entity id is returned to the calling application.  Typically, this id is stored in a SHARED LONG variable so that it may be referenced in game event functions.
```vb
CONST SEQ_IDLE = 1
CONST SEQ_WALK_RIGHT = 2
CONST SEQ_WALK_LEFT = 3

GXSceneCreate 320, 200

DIM SHARED warhog AS LONG
warhog = GXEntityCreate("img/warhog.png", 16, 16, 5)
GXEntityAnimate warhog, SEQ_IDLE, 10
```

## See Also
[GXEntityCreate](GXEntityCreate)
[GX](GX)