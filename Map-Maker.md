## Using the GX Map Maker
The GX Map Maker allows game makers to create tile-based maps that can be imported for use in GX games. It is built in [QB64](https://www.qb64.org) using both the GX engine and the [Inform](https://www.qb64.org/inform/) GUI framework.
The GX Map Maker currently supports:
- Tiled map creation and management
- Support for multiple tile layers
- Support for animated tiles
- Support for orthogonal and isometric tilesets

## User Interface
![](https://github.com/boxgaming/gx/raw/main/project/wiki/mm-02.png)  
### Main Menu
The main application functions are accessible via the Main Menu.  
- The File menu provides the ability to open, save and create new maps.  
- The Map menu provides the ability to set the zoom level of the map view (Canvas) and resize the current map.  
- The Tileset menu provides the ability to set the zoom level of the tileset view and replace the current tileset image.
- The Help menu provides a quick link to view this reference as well as version information.

### Title Bar
The title bar displays the name of the currently loaded map.  If this is a new map that has not been saved, "&lt;New Map&gt;" will appear here.

### Canvas
The canvas displays the map and allows the user to make edits by placing tiles selected from the Tileset or from a selection area on the map.  The map position can be scrolled by using the WSAD or arrow keys when the Canvas has the mouse focus.

### Tileset
The tileset view displays the tileset image containing the various tiles which can be placed on the map.  One or more tiles can be selected from this list for placement on the current map layer.  The tileset view can be scrolled by using the WSAD or arrow keys when the Tileset view has the mouse focus.

### Status Bar
The status bar displays information about the last action performed.

### Layer Controls
The layer controls provide the ability to:
- Add, insert and remove layers
- Set the visibility of a selected layer
- Set the current edit layer

### Map Size
This label displays the size in tile columns and rows of the currently loaded map.

### Tile Properties
This control displays the id and animation information, if present, for the currently selected tile.

## Creating a New Map
Select the New option from the File Menu.  This will load the new map dialog.

![](https://github.com/boxgaming/gx/raw/main/project/wiki/mm-01.png)

Specify the size of the map to create by setting the total number of columns and rows of tiles.  Select a tileset image and indicate the size in pixels of each tile.  The tileset image should have all of the tile images on a single sheet with no spacing between each tile.  For example, the overworld.png tilesheet image in the samples/overworld/img directory contains a sheet of 16x16 tiles:

![](https://github.com/boxgaming/gx/raw/main/samples/overworld/img/overworld.png)

## Editing the Map
In order to make changes to the map, select a tile from the tileset.  The currently selected tile will be framed with a yellow outline and information about the selected tile will display in the Tile Properties:

Clicking on the map will place the selected tile at the cursor location.

Multiple tiles can be selected as a block.  Click and drag the mouse to select a block of tiles:

The map cursor will now be resized to the size of the tile selection.  Click the map to place the selected tiles at the cursor location:


## Working with Layers

## Animating Tiles

## Isometric Maps
