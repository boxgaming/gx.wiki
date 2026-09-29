## Syntax
**GXKeyInput** _keyCode%_, _deviceInput As GXDeviceInput_

## Description
Convenience method to define a device input for a keyboard key.

## Parameters
- The _keyCode%_ parameter indicates the keyboard key for which the device input will be defined.  
  The value of the _keyCode%_ parameter must be one of the [Key Codes](Constants#keyboard) constants.
- The _deviceInput_ parameter is a GXDeviceInput type which will be configured by the method for testing whether the indicated key is pressed. 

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