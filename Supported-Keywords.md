The following table lists the QB64 keywords that are currently supported by the GX web publisher. If not listed here then the assumption can be made that the keyword is not supported.  This page will be updated as additional keyword support is added to the QB2JS converter.

|Keyword|Support|Notes|
|-------|--------|--------|
|[_Continue](https://wiki.qb64.org/wiki/CONTINUE)|Full||
|[_Delay](https://wiki.qb64.org/wiki/DELAY)|Full||
|[_FontWidth](https://wiki.qb64.org/wiki/FONTWIDTH)|Partial|Only monotype default font 16 supported at present|
|[_Height](https://wiki.qb64.org/wiki/HEIGHT)|Full||
|[_Limit](https://wiki.qb64.org/wiki/LIMIT)|Limited|At present this is really just an arbitrary sleep|
|[_KeyDown](https://wiki.qb64.org/wiki/KEYDOWN)|None|See [[GXKeyDown]]|
|[_KeyHit](https://wiki.qb64.org/wiki/KEYHIT)|None|Always returns 0 - really only here for existing games that are using any keypress as an exit condition for the game loop|
|[_NewImage](https://wiki.qb64.org/wiki/NEWIMAGE)|Limited|Only used presently for establishing custom screen sizes|
|[_Pi](https://wiki.qb64.org/wiki/PI)|Full||
|[_PrintString](https://wiki.qb64.org/wiki/PRINTSTRING)|||
|[_PrintWidth](https://wiki.qb64.org/wiki/PRINTWIDTH)|Partial|Only monotype font 16 supported at present|
|[_RGB](https://wiki.qb64.org/wiki/RGB)|Partial|The optional imageHandle parameter is ignored|
|[_RGB32](https://wiki.qb64.org/wiki/RGB32)|Full||
|[_Round](https://wiki.qb64.org/wiki/ROUND)|Full||
|[_Title](https://wiki.qb64.org/wiki/TITLE)|Full||
|[_Trim](https://wiki.qb64.org/wiki/TRIM)|Full||
|[_Width](https://wiki.qb64.org/wiki/WIDTH)|Full||
|&nbsp;| | |
|[Abs](https://wiki.qb64.org/wiki/ABS)|Full||
|[Asc](https://wiki.qb64.org/wiki/ASC)|Full||
|[Atn](https://wiki.qb64.org/wiki/ATN)|Full||
|[Chr$](https://wiki.qb64.org/wiki/CHR$)|Full||
|[Cls](https://wiki.qb64.org/wiki/CLS)|Partial|No support for optional method and bgColor parameters|
|[Color](https://wiki.qb64.org/wiki/COLOR)|Partial|Only supports colors defined with RGB/RGB32 at present|
|[Cos](https://wiki.qb64.org/wiki/COS)|Full||
|[Do...Loop](https://wiki.qb64.org/wiki/DO...LOOP)|Full||
|[Exit](https://wiki.qb64.org/wiki/EXIT)|Full||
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
|[Right$](https://wiki.qb64.org/wiki/RIGHT$)|Full||
|[RTrim$](https://wiki.qb64.org/wiki/RTRIM$)|Full||
|[Rnd](https://wiki.qb64.org/wiki/RND)|Partial|Parameters passed to this method are ignored.  A new random number is generated for each call.|
|[Screen](https://wiki.qb64.org/wiki/SCREEN)|Partial|Optional active_page and visual_page parameters are not supported.|
|[Select Case](https://wiki.qb64.org/wiki/SELECT_CASE)|Partial|No support currently for "CASE IS" or "SELECT EVERYCASE"|
|[Sgn](https://wiki.qb64.org/wiki/SGN)|Full||
|[Sin](https://wiki.qb64.org/wiki/SIN)|Full||
|[Sleep](https://wiki.qb64.org/wiki/SLEEP)|Full||
|[Sqr](https://wiki.qb64.org/wiki/SQR)|Full||
|[Str$](https://wiki.qb64.org/wiki/STR$)|Full||
|[Tan](https://wiki.qb64.org/wiki/TAN)|Full||
|[UBound](https://wiki.qb64.org/wiki/UBOUND)|Partial|Not currently supporting the optional dimension parameter.|
|[UCase$](https://wiki.qb64.org/wiki/UCASE$)|Full||
|[Val](https://wiki.qb64.org/wiki/VAL)|Full||
