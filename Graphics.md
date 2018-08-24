## Table of contents

* [lmGraphic_Load](Graphics#lmgraphic_load)
* [lmGraphic_Copy](Graphics#lmgraphic_copy)
* [lmGraphic_SetBlending](Graphics#lmgraphic_setblending)
* [lmDestroy_Graphic](Graphics#lmdestroy_graphic)


## lmGraphic_Load

Use to load a graphic from a file.

### Syntax

```C
lmGraphic* lmGraphic_Load(const char* lmGraphic_File)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| const char* lmGraphic_File| A path to the _PNG_ file. |

### Return value

Function returns a [lmGraphic](Type-definitions#lmgraphic) pointer to the loaded graphic.

### Remarks

Do not forget to destroy such a graphic using [lmDestroy_Graphic](Graphics#lmdestroy_graphic) function.


## lmGraphic_Copy

Use to copy a fragment of an existing graphic to a new one.

### Syntax

```C
lmGraphic* lmGraphic_Copy(lmGraphic* lmGraphic_Pointer,
                          lmRectangle lmGraphic_Rectangle)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmGraphic](Type-definitions#lmgraphic)* lmGraphic_Pointer | A pointer to the graphic loaded by [lmGraphic_Load](Graphics#lmgraphic_load) function or created by [lmGraphic_Copy](Graphics#lmgraphic_copy), [lmMap_Render](Map#lmmap_render) or [lmScreen_Shot](Screen#lmscreen_shot) function. |
| [lmRectangle](Type-definitions#lmrectangle) lmScreen_Rectangle | A position on the existing graphic and dimensions of the fragment to be copied. |

### Return value

Function returns a [lmGraphic](Type-definitions#lmgraphic) pointer to the copied graphic.

### Remarks

Do not forget to destroy such a graphic using [lmDestroy_Graphic](Graphics#lmdestroy_graphic) function.


## lmGraphic_SetBlending

Use to set blending options of a graphic.

### Syntax

```C
void lmGraphic_SetBlending(lmGraphic* lmGraphic_Pointer,
                           lmBlending lmGraphic_Blending,
                           lmColor lmGraphic_Color)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmGraphic](Type-definitions#lmgraphic)* lmGraphic_Pointer | A pointer to the graphic loaded by [lmGraphic_Load](Graphics#lmgraphic_load) function or created by [lmGraphic_Copy](Graphics#lmgraphic_copy), [lmMap_Render](Map#lmmap_render) or [lmScreen_Shot](Screen#lmscreen_shot) function. |
| [lmBlending](Enumerations#lmblending) lmGraphic_Blending | A blending kind, pass [lmBlending_Alpha](Enumerations#lmblending) to use to a default alpha blending. |
| [lmColor](Type-definitions#lmcolor) lmGraphic_Color | A color value to be multiplied while accessing the graphic, pass 0xFFFFFFFF to not use this effect. |


## lmDestroy_Graphic

Use to destroy a graphic.

### Syntax

```C
void lmDestroy_Graphic(lmGraphic* lmGraphic_Pointer)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmGraphic](Type-definitions#lmgraphic)* lmGraphic_Pointer | A pointer to the graphic loaded by [lmGraphic_Load](Graphics#lmgraphic_load) function or created by [lmGraphic_Copy](Graphics#lmgraphic_copy), [lmMap_Render](Map#lmmap_render) or [lmScreen_Shot](Screen#lmscreen_shot) function. |

### Remarks

This function sets the given pointer to NULL, passing NULL is also handled.

