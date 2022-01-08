The following table lists the QB64 keywords that are currently supported by the GX web publisher. This page will be updated as additional keyword support is added to the QB2JS converter.

|Keyword|Support|Notes|
|-------|--------|--------|
|[_Delay](https://wiki.qb64.org/wiki/DELAY)|Full||
|[_FontWidth](https://wiki.qb64.org/wiki/FONTWIDTH)|Partial|Only monotype default font 16 supported at present|
|[_Height](https://wiki.qb64.org/wiki/HEIGHT)|Full||
|[_Limit](https://wiki.qb64.org/wiki/LIMIT)|Limited|At present this is really just an arbitrary sleep|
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
|[Cls](https://wiki.qb64.org/wiki/CLS)|Full||
|[Color](https://wiki.qb64.org/wiki/COLOR)|Partial|Only supports colors defined with RGB/RGB32 at present|
|[Cos](https://wiki.qb64.org/wiki/COS)|Full||
|[Fix](https://wiki.qb64.org/wiki/FIX)|Fix||
|[Input](https://wiki.qb64.org/wiki/INPUT)|Partial|No support for prompts or multiple input variables|
|[InStr](https://wiki.qb64.org/wiki/INSTR)|Full||
|[Int](https://wiki.qb64.org/wiki/INT)|Full||
|[Left$](https://wiki.qb64.org/wiki/LEFT$)|Full||
|[LCase$](https://wiki.qb64.org/wiki/LCASE$]|Full||
|[Len](https://wiki.qb64.org/wiki/LEN)|Full||
|[Line](https://wiki.qb64.org/wiki/LINE)|Partial|No support for dashed/dotted line patterns|
|[Line Input](https://wiki.qb64.org/wiki/LINE-INPUT)|Partial|No support for optional prompt|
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
