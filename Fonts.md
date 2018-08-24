## Table of contents

* [lmFont_Load](Fonts#lmfont_load)
* [lmDestroy_Font](Fonts#lmdestroy_font)


## lmFont_Load

Use to load a font from a file.

### Syntax

```C
lmFont* lmFont_Load(const char* lmFont_File,
                    lmStyle lmFont_Style,
                    int lmFont_Height,
                    int lmFont_Outline,
                    lmHinting lmFont_Hinting,
                    lmBool lmFont_Kerning)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| const char* lmFont_File | A path to the _TTF_ file. |
| [lmStyle](Enumerations#lmstyle) lmFont_Style | Font styles OR'd together. |
| int lmFont_Height | A height of the font measured in pixels. |
| int lmFont_Outline | An additional outline of the font measured in pixels. Pass 0 to not use the outline. |
| [lmHinting](Enumerations#lmhinting) lmFont_Hinting | A type of [hinting](https://en.wikipedia.org/wiki/Font_hinting), you probably want to pass [lmHinting_Normal](Enumerations#lmhinting). |
| [lmBool](Enumerations#lmbool) lmFont_Kerning | Pass [lmTrue](Enumerations#lmbool) to use [kerning](https://en.wikipedia.org/wiki/Kerning), otherwise pass [lmFalse](Enumerations#lmbool). |

### Return value

Function returns a [lmFont](Type-definitions#lmfont) pointer to the loaded font.

### Remarks

Do not forget to destroy such a font using [lmDestroy_Font](Fonts#lmdestroy_font) function.


## lmDestroy_Font

Use to destroy a font.

### Syntax

```C
void lmDestroy_Font(lmFont* lmFont_Pointer)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmFont](Type-definitions#lmfont)* lmFont_Pointer | A pointer to the font loaded by [lmFont_Load](Fonts#lmfont_load) function. |

### Remarks

This function sets the given pointer to NULL, passing NULL is also handled.

