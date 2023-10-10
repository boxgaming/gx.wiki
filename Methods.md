## Scene
|Method|Description|
|-------|-----------|
|GXSceneCreate|Creates a new scene with the specified pixel width and height.|
|GXSceneWindowSize|Scales the scene to the specified window size.|
|GXSceneScale|Scales the scene by the specified scale factor.|
|GXSceneResize|Resize the scene with the specified pixel width and height.|
|GXSceneDraw|Draw the scene. This method is called automatically when GX is managing the event/game loop. Call this method for each page draw event when the event/game loop is being handled externally.|
|GXSceneMove|Moves the scene position by the number of pixels specified by the dx and dy values.|
|GXScenePos|Positions the scene at the specified x and y coordinates. The default position for a scene is (0,0). Negative x and y values are valid.|
|GXSceneX|Returns the scene's current y position.|
|GXSceneY|Returns the scene's current y position.|
|GXSceneWidth|Returns the scene width.|
|GXSceneHeight|Returns the scene height.|
|GXSceneColumns|Returns the number of tile columns that can be displayed within the scene. This value will be zero unless a tiled map has been created or loaded.|
|GXSceneRows|Returns the number of tile rows that can be displayed within the scene. This value will be zero unless a tiled map has been created or loaded.|
|GXSceneStart|Start the game loop. This method will not return control to the calling program until the game loop is interrupted with the GXSceneStop method.  Game events will be sent to the GXOnGameEvent method during the game loop execution.|
|GXSceneUpdate||
|GXSceneFollowEntity||
|GXSceneConstrain||
|GXSceneStop||
|GXSceneStop|Stop the game loop. This method will cause the game loop to end and return control to the calling program.|
|GXSceneEmbedded||

## Entity (Sprite) Management
|Method|Description|
|-------|-----------|
|GXEntityAnimate||
|GXEntityAnimateStop||
|GXEntityAnimateMode||
|GXEntityCreate||
|GXScreenEntityCreate||
|GXEntityVisible||
|GXEntityMove||
|GXEntityPos||
|GXEntityVX||
|GXEntityVY||
|GXEntityX||
|GXEntityY||
|GXEntityWidth||
|GXEntityHeight||
|GXEntityFrameNext||
|GXEntityFrameSet||
|GXEntityFrame||
|GXEntitySequence||
|GXEntitySequences||
|GXEntityFrames||
|GXEntityFrames||
|GXEntityType||
|GXEntityMapLayer||
|GXEntityApplyGravity||
|GXEntityCollisionOffset||
|GXEntityCollisionOffsetLeft||
|GXEntityCollisionOffsetTop||
|GXEntityCollisionOffsetRight||
|GXEntityCollisionOffsetBottom||
|GXEntityCollide||

## Background
|Method|Description|
|-------|-----------|
|GXBackgroundAdd||
|GXBackgroundWrapFactor||
|GXBackgroundClear||

## Map
|Method|Description|
|-------|-----------|
|GXMapCreate||
|GXMapColumns||
|GXMapRows||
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

## Tilesets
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

## Bitmap Fonts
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
|GXKeyDown||
|GXKeyInput||
|GXDeviceInputDetect||
|GXDeviceInputTest||
|GXDeviceName||
|GXDeviceTypeName||
|GXInputTypeName||
|GXKeyButtonName||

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
|GXGravity||
|GXFullScreen|Gets/sets the fullscreen status.  When set to true the scene content will stretch to fill the entire screen. This value is set to false by default.|
|GXFrameRate|Gets/sets the current frame rate (expressed in frames-per-second or FPS). The default value for the frame rate is 60.|
|GXSleep||
|GXMouseX||
|GXMouseY||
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