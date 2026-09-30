## GX API Reference
- [Constants](Constants)
- [Types](#types)
- [Methods](#methods)
  - [Scene](#scene)
  - [Entity](#entity)
  - [Background](#background)
  - [Map](#map)
  - [Tileset](#tileset)
  - [Font](#font)
  - [Device Input](#device-input)
  - [Sound](#sound)
  - [Miscellaneous](#miscellaneous)
  - [Debugging](#debugging)

# Types
The GX API defines the following custom types which are utilized by the engine methods:

## GXDeviceInput
Defines a generic device input event. It can represent a button press, axis or wheel movement from the keyboard, mouse, or game controller.  
This type contains the following members:
|Field|Description|
|-----|-----------|
|deviceId|The system assigned id for the input device|
|deviceType|Indicates the type of input device<br>GXDEVICE_KEYBOARD, GXDEVICE_MOUSE, or GXDEVICE_CONTROLLER|
|inputType|Indicates the type of input<br>GXDEVICE_BUTTON, GXDEVICE_AXIS, or GXDEVICE_WHEEL|
|inputId|The system assigned id for the specific input control|
|inputValue|The input value for which the device input will be tested|

## GXEvent
Contains information about a game event which is passed to the [GXOnGameEvent](GXGameEvent) method.

## GXPosition
Defines a coordinate position by a specified x and y value.

# Methods

## Scene
|Method|Description|
|-------|-----------|
|[GXSceneCreate](GXSceneCreate)|Creates a new scene with the specified pixel width and height.|
|[GXSceneWindowSize](GXSceneWindowSize)|Scales the scene to the specified window size.|
|[GXSceneScale](GXSceneScale)|Scales the scene by the specified scale factor.|
|[GXSceneResize](GXSceneResize)|Resize the scene with the specified pixel width and height.|
|[GXSceneDraw](GXSceneDraw)|Draw the scene. This method is called automatically when GX is managing the event/game loop. Call this method for each page draw event when the event/game loop is being handled externally.|
|[GXSceneMove](GXSceneMove)|Moves the scene position by the number of pixels specified by the dx and dy values.|
|[GXScenePos](GXScenePos)|Positions the scene at the specified x and y coordinates. The default position for a scene is (0,0). Negative x and y values are valid.|
|[GXSceneX](GXSceneX)|Returns the scene's current y position.|
|[GXSceneY](GXSceneY)|Returns the scene's current y position.|
|[GXSceneWidth](GXSceneWidth)|Returns the scene width.|
|[GXSceneHeight](GXSceneHeight)|Returns the scene height.|
|[GXSceneColumns](GXSceneColumns)|Returns the number of tile columns that can be displayed within the scene. This value will be zero unless a tiled map has been created or loaded.|
|[GXSceneRows](GXSceneRows)|Returns the number of tile rows that can be displayed within the scene. This value will be zero unless a tiled map has been created or loaded.|
|[GXSceneStart](GXSceneStart)|Start the game loop. This method will not return control to the calling program until the game loop is interrupted with the GXSceneStop method.  Game events will be sent to the GXOnGameEvent method during the game loop execution.|
|GXSceneUpdate||
|GXSceneFollowEntity||
|GXSceneConstrain||
|[GXSceneStop](GXSceneStop)|Stop the game loop. This method will cause the game loop to end and return control to the calling program.|
|GXSceneEmbedded||

## Entity
|Method|Description|
|-------|-----------|
|[GXEntityAnimate](GXEntityAnimate)|Animates a specified entity.|
|[GXEntityAnimateStop](GXEntityAnimateStop)|Stops animation of the current animation sequence.|
|[GXEntityAnimateMode](GXEntityAnimateMode)|Gets or sets the animation mode of a specified entity.|
|[GXEntityCreate](GXEntityCreate)|Creates a new game entity. In GX an entity is an object that can be placed into and interact with the game world. An entity has an x and y position, a height and width, as well as basic physics properties like velocity. An entity is created from a spritesheet image. Each row of the spritesheet should contain a separate animation sequence.|
|GXScreenEntityCreate|Creates a new screen entity. The parameters and usage are identical to the [GXEntityCreate](GXEntityCreate) method.  However, unlike regular entities, screen entities use absolute screen pixel coordinates and are rendered on top of all map layers and regular entities.  Screen entities do not trigger any collision events.  Screen entities are useful for elements which should not change with the scene position, like HUD elements.|
|[GXEntityVisible](GXEntityVisible)|Gets or sets the visibility of a given entity.|
|[GXEntityMove](GXEntityMove)|Move the specified entity relative to its current position.|
|[GXEntityPos](GXEntityPos)|Position the entity at the specified x and y pixel coordinates.|
|[GXEntityVX](GXEntityVX)|Gets or sets the horizontal velocity (vx) of the specified entity. The value of the horizontal velocity (vx) is specified as the number of pixels per second. A positive value indicates movement to the right. A negative value indicates movement to the left.|
|[GXEntityVY](GXEntityVY)|Gets or sets the vertical velocity (vx) of the specified entity. The value of the vertical velocity (vx) is specified as the number of pixels per second. A positive value indicates downward movement. A negative value indicates upward movement.|
|[GXEntityX](GXEntityX)|Returns the horizontal (x) position of the specified entity.|
|[GXEntityY](GXEntityY)|Returns the vertical (y) position of the specified entity.|
|[GXEntityWidth](GXEntityWidth)|Returns the width of the specified entity.|
|[GXEntityHeight](GXEntityHeight)|Returns the height of the specified entity.|
|[GXEntityFrameNext](GXEntityFrameNext)|Advance to the next animation frame in the current animation sequence for a specified entity.|
|[GXEntityFrameSet](GXEntityFrameSet)|Set the current animation frame for a specified entity.|
|GXEntityFrame|Returns the current animation frame of a specified entity.|
|GXEntitySequence|Returns the current animation sequence of a specified entity.|
|GXEntitySequences|Returns the number of animation sequences for a given entity.|
|GXEntityFrames|Returns the number of animation frames for a specific entity in a given sequence.|
|GXEntityType|Gets or sets a custom type identifier for a given entity.|
|GXEntityMapLayer|Sets the map layer at which the entity should be rendered.|
|[GXEntityApplyGravity](GXEntityApplyGravity)|Gets or sets the "apply gravity" mode of a specified entity.|
|[GXEntityCollisionOffset](GXEntityCollisionOffset)|Sets the collision offset for a specified entity. By default the collision rectangle is set to the border of the entity as defined by its height and width. A smaller or larger area can be defined for collision detection with this method.|
|GXEntityCollisionOffsetLeft|Returns the left collision offset for a given entity.|
|GXEntityCollisionOffsetTop|Returns the top collision offset for a given entity.|
|GXEntityCollisionOffsetRight|Returns the right collision offset for a given entity.|
|GXEntityCollisionOffsetBottom|Returns the bottom collision offset for a given entity.|
|GXEntityCollide|Returns true if two specified entities' collision areas are currently overlapping.|

## Background
|Method|Description|
|-------|-----------|
|[GXBackgroundAdd](GXBackgroundAdd)|Adds a new background image to the current scene.|
|GXBackgroundWrapFactor||
|[GXBackgroundClear](GXBackgroundClear)|Removes all background images from the scene.|

## Map
|Method|Description|
|-------|-----------|
|GXMapCreate||
|[GXMapColumns](GXMapColumns)|Returns the width of the map in tile columns.|
|[GXMapRows](GXMapRows)|Returns the height of the map in tile rows.|
|GXMapLayers||
|GXMapLayerVisible||
|GXMapLayerVisible||
|GXMapLayerAdd||
|GXMapLayerInsert||
|GXMapLayerRemove||
|GXMapResize||
|GXMapDraw||
|GXMapTilePosAt||
|GXMapTile||
|GXMapTileDepth||
|GXMapTileAdd||
|GXMapTileRemove||
|GXMapVersion||
|GXMapSave||
|GXMapLoad||
|GXMapIsometric||

## Tileset
|Method|Description|
|-------|-----------|
|GXTilesetCreate||
|GXTilesetReplaceImage||
|GXTilesetLoad||
|GXTilesetSave||
|GXTilesetPos||
|GXTilesetWidth||
|GXTilesetHeight||
|GXTilesetColumns||
|GXTilesetRows||
|GXTilesetFilename||
|GXTilesetImage||
|GXTilesetAnimationCreate||
|GXTilesetAnimationAdd||
|GXTilesetAnimationRemove||
|GXTilesetAnimationFrames||
|GXTilesetAnimationSpeed||

## Font
|Method|Description|
|-------|-----------|
|GXFontCreate||
|GXFontWidth%||
|GXFontHeight%||
|GXFontCharSpacing%||
|GXFontLineSpacing||
|GXDrawText||


## Device Input
|Method|Description|
|-------|-----------|
|[GXKeyDown](GXKeyDown)|Returns a true or false value indicating whether the key identified by the keyCode% paramter is currently being pressed. [Key codes constants](https://github.com/boxgaming/gx/wiki/Constants#keyboard) are defined with the prefix "GXKEY_".|
|[GXKeyInput](GXKeyInput)|Convenience method to define a device input for a keyboard key.|
|[GXDeviceInputDetect](GXDeviceInputDetect)|Waits for an input from the keyboard, mouse or game controller and populates the specified deviceInput.|
|[GXDeviceInputTest](GXDeviceInputTest)|Returns a true or false value indicating whether the specified device input is currently being activated.  Device input can be defined as a button press, axis or wheel movement from the keyboard, mouse, or game controller|
|GXDeviceName|Returns a human readable name for a given device id|
|GXDeviceTypeName|Returns a human readable name for a given device type id|
|GXInputTypeName|Returns a human readable name for a given input type id|
|GXKeyButtonName|Returns a human readable name for a given keyboard input value|

## Sound
|Method|Description|
|-------|-----------|
|GXSoundLoad||
|GXSoundPlay||
|GXSoundRepeat||
|GXSoundVolume||
|GXSoundPause||
|GXSoundStop||
|GXSoundMuted||

## Miscellaneous
|Method|Description|
|-------|-----------|
|[GXFullScreen](GXFullScreen)|Gets or sets the fullscreen status.  When set to true the scene content will stretch to fill the entire screen. This value is set to false by default.|
|[GXFrame](GXFrame)|Returns the current frame. This is a frame counter that starts when [GXSceneStart](GXSceneStart) is called. It is initially set to zero and is incremented on each frame.|
|[GXFrameRate](GXFrameRate)|Gets or sets the current frame rate (expressed in frames-per-second or FPS). The default value for the frame rate is 60.|
|GXSleep||
|GXMouseX|Returns the current mouse x position.|
|GXMouseY|Returns the current mouse y position.|
|GXGravity||
|GXHardwareAcceleration||

## Debugging
|Method|Description|
|-------|-----------|
|GXDebug||
|GXDebugScreenEntities||
|GXDebugFont||
|GXDebugTileBorderColor||
|GXDebugEntityBorderColor||
|GXDebugEntityCollisionColor||