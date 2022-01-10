GX has the ability to convert your GX-based QB64 game into a web version that can be run in a browser and published online to locations like itch.io.

## Examples ##
* [Sleighless](https://boxgm.itch.io/sleighless) - Holiday-themed Platformer
* [The Legend of GX](https://boxgm.itch.io/the-legend-of-gx) - Demonstration of a classic NES title
* [QB2JS Sandbox](https://boxgm.itch.io/qb2js) - Demonstrates exporting various QB64 applications to the web.

## Running the Converter ##
* Open a command line window and cd to the gx/tools directory.
* Build the tools with the build.bat or build.sh depending on what OS you are on.
  * This step will only need to be run once after you have downloaded GX
* Run the gx2web converter (ex: ./gx2web ../samples/overworld/overworld.bas).  The resulting web assets will be placed into an output folder in the dist directory.

### Sample Conversion Output ###
```
C:\Basic\projects\gx\tools>gx2web ..\samples\overworld\overworld.bas
Converting game [overworld] from source [overworld.bas] in directory [..\samples\overworld]...
Preparing output directory [C:\Basic\projects\gx\tools\dist\overworld]
Converting QB64 to Javascript...
        1 file(s) copied.
Copying images...
..\samples\overworld\img\character.png
..\samples\overworld\img\coin.png
..\samples\overworld\img\fire.png
..\samples\overworld\img\flag.png
..\samples\overworld\img\objects.png
..\samples\overworld\img\overworld.png
        6 file(s) copied.
Copying sounds...
Converting maps...
 -> overworld.gxm
Copying web framework...
C:\Basic\projects\gx\tools\web\dev.html
C:\Basic\projects\gx\tools\web\fullscreen.png
C:\Basic\projects\gx\tools\web\gx-logo.png
C:\Basic\projects\gx\tools\web\gx.js
C:\Basic\projects\gx\tools\web\index.html
C:\Basic\projects\gx\tools\web\play.png
C:\Basic\projects\gx\tools\web\qb64.js
C:\Basic\projects\gx\tools\web\test.html
C:\Basic\projects\gx\tools\web\qb64\font.png
9 File(s) copied
C:\Basic\projects\gx\tools\dist\overworld\gx
tmp\__gx_font_default.png
tmp\__gx_font_default_black.png
        2 file(s) copied.
```

## Testing the Web Version ##
You can test out the results by running the included lightweight webserver (tools/webserver.exe) and opening a new browser window to the output location (ex: http://localhost:8080/dist/overworld/index.html).

![](https://github.com/boxgaming/gx/raw/main/project/wiki/gx2web-01.png)

### Development Mode ###
Development mode will allow you to make changes to the game source code and update the web view right in the browser.  This mode is only available when using the included webserver. Use the same URL as the test view, only replacing the "index.html" with "dev.html" (e.g. http://localhost:8080/dist/overworld/dev.html).

![](https://github.com/boxgaming/gx/raw/main/project/wiki/gx2web-02.png)

## QB64 Language Support ##
The GX-to-Web converter supports a large subset of the QB64/QBasic syntax.  In addition to the GX API, the converter also supports the following standard 
QB64 keywords: [Supported Keywords](Supported-Keywords).

Current limitations include:
* Variables must be declared with a DIM/REDIM statement
  * Multiple comma separated variables on a single DIM line is not currently supported
  * DIM AS _TYPE_ _varname_ syntax is not supported
  * Limited support for resizing arrays with REDIM. 
    * _PRESERVE keyword is not currently supported.
  * STATIC variables are not currently supported.
* All mathematical operators are supported with the exception of the integer division operator ( \\ )
* All conditional operations are supported with the exception of XOR
* All data types including custom TYPEs are supported with the exception of the following:
  * Fixed length strings are not supported (String*n)
  * _BIT type with specific length (_BIT*n)
  * _MEM data type is not supported
* Precompiler directives (e.g. $Include, $Checking) are currently ignored