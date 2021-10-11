## The World
The world is an imaginary two-dimensional space that expands out forever* in every direction (north, south, east and west).  Positions in this flat expanse are identified by X and Y pixel coordinates.  Negative coordinates indicate positions north or east of the universe center (0, 0).
![](https://raw.githubusercontent.com/boxgaming/gx/main/project/wiki/world.png)  
_* By forever we mean any position between (-2147483648, -2147483648) and (2147483647, 2147483647)_  
_** Yes, I know this drawing is not to scale.  It was made quickly in MS Paint._

## Entities
An entity is any object that can be placed in the world.  Entities have X and Y positions that indicate their location in the world.  Movement can be indicated by setting an entity's X and/or Y velocity.  Entities can be visible or hidden and can be rendered programmatically or can have their appearance automatically rendered from a sprite sheet image.