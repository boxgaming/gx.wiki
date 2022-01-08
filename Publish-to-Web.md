GX has the ability to convert your GX-based QB64 game into a web version that can be run in a browser and published online to locations like itch.io.

To try it out:
* Open a command line window and cd to the gx/tools directory.
* Build the tools with the build.bat or build.sh depending on what OS you are on.
* Run the gx2web converter (ex: ./gx2web ../samples/overworld/overworld.bas).  The resulting web assets will be placed into an output folder in the dist directory.

You can test out the results by running the included lightweight webserver and opening a new browser window to the output location (ex: http://localhost:8080/dist/overworld/index.html).

The GX-to-Web converter supports a large portion of the QB64/QBasic syntax.  In addition to the GX API, the converter also supports the following standard [QB64 keywords](Supported-Keywords).

### Examples ###
* [Sleighless](https://boxgm.itch.io/sleighless) - Holiday-themed Platformer
* [The Legend of GX](https://boxgm.itch.io/the-legend-of-gx) - Demonstration of a classic NES title
* [QB2JS Sandbox](https://boxgm.itch.io/qb2js) - Demonstrates exporting various QB64 applications to the web.