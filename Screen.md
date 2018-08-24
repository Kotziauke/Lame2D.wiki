## Table of contents

* [lmScreen_Clear](Screen#lmscreen_clear)
* [lmScreen_Refresh](Screen#lmscreen_refresh)
* [lmScreen_GetColor](Screen#lmscreen_getcolor)
* [lmScreen_Shot](Screen#lmscreen_shot)


## lmScreen_Clear

Use to clear a screen using a given color.

### Syntax

```C
void lmScreen_Clear(lmColor lmScreen_Color)
```

### Function parameters

| Parameter | Definition |
| --- | --- |
| [lmColor](Type-definitions#lmcolor) lmScreen_Color | A color value used to clear the screen. |


## lmScreen_Refresh

Use to show changes made to a screen.

### Syntax

```C
double lmScreen_Refresh()
```

### Return value

Function returns an approximate number of frames per second.


## lmScreen_GetColor

Use to get a color value from a given position on a screen.

### Syntax

```C
lmColor lmScreen_GetColor(lmPoint lmScreen_Point)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmPoint](Type-definitions#lmpoint) lmScreen_Point | The position on the screen to get the color value from. |

### Return value

Function returns the color value from the given position on the screeen.


## lmScreen_Shot

Use to copy a screen content to a graphic.

### Syntax

```C
lmGraphic* lmScreen_Shot(void)
```

### Return value

Function returns a [lmGraphic](Type-definitions#lmgraphic) pointer to the graphic containing the copied screen.

## Remarks

Do not forget to destroy such a graphic using [lmDestroy_Graphic](Graphic#lmdestroy_graphic) function.

