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
The main application functions are accessible via the Main Menu.  The File menu provides the ability to open, save and create new maps.  The Map menu provides the ability to set the zoom level of the map view (Canvas) and resize the current map.  The Tileset menu provides the ability to set the zoom level of the tileset view and replace the current tileset image.

### Title Bar
The title bar displays the name of the currently loaded map.  If this is a new map that has not been saved, "<New Map>" will appear here.

### Canvas
The canvas displays the map and allows the user to edit the map by placing tiles selected from the Tileset or from a selection area on the map.  The map position can be changed by using the WSAD or arrow keys when the Canvas has the mouse focus.

### Tileset
The tileset view displays the tiles

## Creating a New Map
Select the New option from the File Menu.  This will load the new map dialog.

![](https://github.com/boxgaming/gx/raw/main/project/wiki/mm-01.png)
