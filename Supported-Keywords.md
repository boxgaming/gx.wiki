The following table lists the QB64 keywords that are currently supported by the GX web publisher. If not listed here then the assumption can be made that the keyword is not supported.  This page will be updated as additional keyword support is added to the QB2JS converter.

## QB64 Extended Keywords
|Keyword|Support|Notes|
|-------|--------|--------|
|[_Alpha32](https://wiki.qb64.org/wiki/ALPHA32)|Full||
|[_Blue](https://wiki.qb64.org/wiki/BLUE)|Partial|Optional imageHandle parameter is not supported|
|[_Blue32](https://wiki.qb64.org/wiki/BLUE32)|Full||
|[_Continue](https://wiki.qb64.org/wiki/CONTINUE)|Full||
|[_Delay](https://wiki.qb64.org/wiki/DELAY)|Full||
|[_FontWidth](https://wiki.qb64.org/wiki/FONTWIDTH)|Partial|Only monotype default font 16 supported at present|
|[_Green](https://wiki.qb64.org/wiki/GREEN)|Partial|Optional imageHandle parameter is not supported|
|[_Green32](https://wiki.qb64.org/wiki/GREEN32)|Full||
|[_Height](https://wiki.qb64.org/wiki/HEIGHT)|Full||
|[InStrRev](https://wiki.qb64.org/wiki/INSTRREV)|Full||
|[_Limit](https://wiki.qb64.org/wiki/LIMIT)|Limited|At present this is really just an arbitrary sleep|
|[_KeyDown](https://wiki.qb64.org/wiki/KEYDOWN)|Limited|See [[GXKeyDown]]|
|[_KeyHit](https://wiki.qb64.org/wiki/KEYHIT)|None|Always returns 0 - really only here for existing games that are using any keypress as an exit condition for the game loop. See [[GXKeyDown]]|
|[_MouseButton](https://wiki.qb64.org/wiki/MOUSEINPUT)|Full||
|[_MouseInput](https://wiki.qb64.org/wiki/MOUSEINPUT)|Partial|Not currently detecting scroll wheel events.|
|[_MouseX](https://wiki.qb64.org/wiki/MOUSEX)|Full||
|[_MouseY](https://wiki.qb64.org/wiki/MOUSEY)|Full||
|[_NewImage](https://wiki.qb64.org/wiki/NEWIMAGE)|Limited|Only used presently for establishing custom screen sizes|
|[_Pi](https://wiki.qb64.org/wiki/PI)|Full||
|[_PrintString](https://wiki.qb64.org/wiki/PRINTSTRING)|Partial|Optional imageHandle parameter is not supported|
|[_PrintWidth](https://wiki.qb64.org/wiki/PRINTWIDTH)|Partial|Only monotype font 16 supported at present|
|[_RGB](https://wiki.qb64.org/wiki/RGB)|Partial|The optional imageHandle parameter is not supported|
|[_Red](https://wiki.qb64.org/wiki/RED)|Partial|The optional imageHandle parameter is not supported|
|[_Red32](https://wiki.qb64.org/wiki/RED32)|Full||
|[_RGB32](https://wiki.qb64.org/wiki/RGB32)|Full||
|[_Round](https://wiki.qb64.org/wiki/ROUND)|Full||
|[_ScreenExists](https://wiki.qb64.org/wiki/SCREENEXISTS)|Limited|Always returns true|
|[_Title](https://wiki.qb64.org/wiki/TITLE)|Full||
|[_Trim](https://wiki.qb64.org/wiki/TRIM)|Full||
|[_Width](https://wiki.qb64.org/wiki/WIDTH)|Full||
|[Abs](https://wiki.qb64.org/wiki/ABS)|Full||
|[Asc](https://wiki.qb64.org/wiki/ASC)|Full||
|[Atn](https://wiki.qb64.org/wiki/ATN)|Full||
|[Chr$](https://wiki.qb64.org/wiki/CHR$)|Full||
|[Cls](https://wiki.qb64.org/wiki/CLS)|Partial|No support for optional method and bgColor parameters|
|[Circle](https://wiki.qb64.org/wiki/CIRCLE)|Partial|No support for optional aspect parameter|
|[Color](https://wiki.qb64.org/wiki/COLOR)|Partial|Only supports colors defined with RGB/RGB32 at present|
|[Command$](https://wiki.qb64.org/wiki/COMMAND$)|Limited|Always returns an empty string|
|[Cos](https://wiki.qb64.org/wiki/COS)|Full||
|[Dim](https://wiki.qb64.org/wiki/DIM)|Partial|"Dim As [Type]" syntax is the best supported option currently|
|[ReDim](https://wiki.qb64.org/wiki/REDIM)|Partial|"ReDim As [Type]" syntax is the best supported option currently|
|[Do...Loop](https://wiki.qb64.org/wiki/DO...LOOP)|Full||
|[End](https://wiki.qb64.org/wiki/END)|Partial|Optional return code parameter is ignored|
|[Exit](https://wiki.qb64.org/wiki/EXIT)|Full||
|[Exp](https://wiki.qb64.org/wiki/EXP)|Full||
|[Fix](https://wiki.qb64.org/wiki/FIX)|Full||
|[For...Next](https://wiki.qb64.org/wiki/FOR...NEXT)|Full||
|[If...Then](https://wiki.qb64.org/wiki/IF...THEN)|Partial|No support for "IF _(condition)_ GOTO"|
|[Input](https://wiki.qb64.org/wiki/INPUT)|Partial|No support for prompts or multiple input variables|
|[InStr](https://wiki.qb64.org/wiki/INSTR)|Full||
|[Int](https://wiki.qb64.org/wiki/INT)|Full||
|[Left$](https://wiki.qb64.org/wiki/LEFT$)|Full||
|[LCase$](https://wiki.qb64.org/wiki/LCASE$)|Full||
|[Len](https://wiki.qb64.org/wiki/LEN)|Full||
|[Line](https://wiki.qb64.org/wiki/LINE)|Partial|No support for dashed/dotted line patterns|
|[Line Input](https://wiki.qb64.org/wiki/LINE_INPUT)|Partial|No support for optional prompt|
|[Locate](https://wiki.qb64.org/wiki/LOCATE)|Partial|Only monotype font 16 supported at present|
|[LTrim$](https://wiki.qb64.org/wiki/LTRIM$)|Full||
|[Mid$](https://wiki.qb64.org/wiki/MID)|Full||
|[Print](https://wiki.qb64.org/wiki/PRINT)|Partial|Only simple screen print statements. No support for line break prevention (;) or comma-separated lists of print values. No file handle support|
|[PSet](https://wiki.qb64.org/wiki/PSET)|Full||
|[Right$](https://wiki.qb64.org/wiki/RIGHT$)|Full||
|[RTrim$](https://wiki.qb64.org/wiki/RTRIM$)|Full||
|[Rnd](https://wiki.qb64.org/wiki/RND)|Partial|Parameters passed to this method are ignored.  A new random number is generated for each call.|
|[Screen](https://wiki.qb64.org/wiki/SCREEN)|Partial|Optional active_page and visual_page parameters are not supported.|
|[Select Case](https://wiki.qb64.org/wiki/SELECT_CASE)|Partial|No support currently for "SELECT EVERYCASE" or "CASE [lowerValue] TO [upperValue]|
|[Sgn](https://wiki.qb64.org/wiki/SGN)|Full||
|[Sin](https://wiki.qb64.org/wiki/SIN)|Full||
|[Sleep](https://wiki.qb64.org/wiki/SLEEP)|Full||
|[Sqr](https://wiki.qb64.org/wiki/SQR)|Full||
|[Str$](https://wiki.qb64.org/wiki/STR$)|Full||
|[Swap](https://wiki.qb64.org/wiki/SWAP)|Full||
|[System](https://wiki.qb64.org/wiki/SYSTEM)|Partial|Optional return code parameter is ignored|
|[Tan](https://wiki.qb64.org/wiki/TAN)|Full||
|[Timer](https://wiki.qb64.org/wiki/TIMER)|Partial|Not currently supporting the optional accuracy parameter.|
|[UBound](https://wiki.qb64.org/wiki/UBOUND)|Partial|Not currently supporting the optional dimension parameter.|
|[UCase$](https://wiki.qb64.org/wiki/UCASE$)|Full||
|[Val](https://wiki.qb64.org/wiki/VAL)|Full||
|[While...WEnd](https://wiki.qb64.org/wiki/WHILE...WEND)|Full||
