The following table lists the QB64 keywords that are currently supported by the GX web publisher. This page will be updated as additional keyword support is added to the QB2JS converter.

|Keyword|Support|Notes|
|-------|--------|--------|
|_Delay|Full||
|_FontWidth|Partial|Only monotype default font 16 supported at present|
|_Height|Full||
|_Limit|Limited|At present this is really just an arbitrary sleep|
|_KeyHit|Limited|Always returns 0 - really only here for existing games that are using any keypress as an exit condition for the game loop|
|_NewImage|Limited|Only used presently for establishing custom screen sizes|
|_Pi|Full||
|_PrintString|||
|_PrintWidth|Partial|Only monotype font 16 supported at present|
|_RGB|Partial|The optional imageHandle parameter is ignored|
|_RGB32|Full||
|_Round|Full||
|_Title|Full||
|_Trim|Full||
|_Width|Full||
||||
|Abs|Full||
|Asc|Full||
|Atn|Full||
|Chr$|Full||
|Cls|Full||
|Color|Partial|Only supports colors defined with RGB/RGB32 at present|
|Cos|Full||
|Fix|Fix||
|Input|Partial|No support for prompts or multiple input variables|
|InStr|Full||
|Int|Full||
|Left$|Full||
|LCase$|Full||
|Len|Full||
|Line|Partial|No support for dashed/dotted line patterns|
|Line Input|Partial|No support for optional prompt|
|Locate|Partial|Only monotype font 16 supported at present|
|LTrim$|Full||
|Mid$|Full||
|Print|Partial|Only simple screen print statements. No support for line break prevention (;) or comma-separated lists of print values, no file handle support|
|Right$|Full||
|RTrim$|Full||
|Rnd|Partial|Parameters passed to this method are ignored.  A new random number is generated for each call.|
|Screen|Partial|Optional active_page and visual_page parameters are not supported.|
|Sgn|Full||
|Sin|Full||
|Sleep|Full||
|Sqr|Full||
|Str$|Full||
|Tan|Full||
|UBound|Partial|Not currently supporting the optional dimension parameter.|
|UCase$|Full||
|[Val](https://wiki.qb64.org/wiki/VAL)|Full||
