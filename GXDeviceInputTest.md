## Syntax
_result%_ = **GXDeviceInputTest** (_deviceInput As GXDeviceInput_)

## Description
Returns a true or false value indicating whether the device input identified by the _deviceInput_ paramter is currently being activated.  

## Examples
_Example1_: Create a scene and start the game loop.  Exit the game loop when the user presses the ESC key.
```qbasic
'$Include: 'gx.bi'

Dim Shared diQuit As GXDeviceInput
GXKeyInput GXKEY_ESC, diQuit

GXSceneCreate 320, 200
GXSceneStart
PRINT "Game Over"

Sub GXOnGameEvent (e As GXEvent)
    Select Case e.event
        Case GXEVENT_UPDATE
            If GXDeviceInputTest(diQuit) Then GXSceneStop
    End Select
End Sub

'$Include: 'gx.bm'
```

## See Also
[Key Codes](Constants#keyboard)  
[GXKeyDown](GXKeyDown)  
[GXKeyInput](GXKeyInput)  
[GXDeviceInputDetect](GXDeviceInputDetect)