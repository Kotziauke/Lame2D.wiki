## Table of contents

* [lmDraw_Point](Drawing#lmdraw_point)
* [lmDraw_Line](Drawing#lmdraw_line)
* [lmDraw_Box](Drawing#lmdraw_box)
* [lmDraw_Rectangle](Drawing#lmdraw_rectangle)
* [lmDraw_Text](Drawing#lmdraw_text)
* [lmDraw_Graphic](Drawing#lmdraw_graphic)
* [lmDraw_GraphicEx](Drawing#lmdraw_graphicex)


## lmDraw_Point

Use to draw a point on a screen.

### Syntax

```C
void lmDraw_Point(lmPoint lmScreen_Point,
                  lmColor lmScreen_Color)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmPoint](Type-definitions#lmpoint) lmScreen_Point | A position on the screen for the point to be drawn. |
| [lmColor](Type-definitions#lmcolor) lmScreen_Color | A color value of the point. |


## lmDraw_Line

Use to draw a line on a screen.

### Syntax

```C
void lmDraw_Line(lmPoint lmScreen_Point1,
                 lmPoint lmScreen_Point2,
                 lmColor lmScreen_Color)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmPoint](Type-definitions#lmpoint) lmScreen_Point1 | A first point of the line on the screen. |
| [lmPoint](Type-definitions#lmpoint) lmScreen_Point2 | A second point of the line on the screen. |
| [lmColor](Type-definitions#lmcolor) lmScreen_Color | A color value of the line. |


## lmDraw_Box

Use to draw an empty rectangle on a screen.

### Syntax

```C
void lmDraw_Box(lmRectangle lmScreen_Rectangle,
                lmColor lmScreen_Color)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmRectangle](Type-definitions#lmrectangle) lmScreen_Rectangle | A position on the screen and dimensions of the box to be drawn. |
| [lmColor](Type-definitions#lmcolor) lmScreen_Color | A color value of the box. |


## lmDraw_Rectangle

Use to draw a filled rectangle on a screen.

### Syntax

```C
void lmDraw_Rectangle(lmRectangle lmScreen_Rectangle,
                      lmColor lmScreen_Color)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmRectangle](Type-definitions#lmrectangle) lmScreen_Rectangle | A position on the screen and dimensions of the rectangle to be drawn. |
| [lmColor](Type-definitions#lmcolor) lmScreen_Color | A color value of the rectangle. |


## lmDraw_Text

Use to draw a text on a screen.

### Syntax

```C
void lmDraw_Text(lmRectangle lmScreen_Rectangle,
                 lmFont* lmFont_Pointer,
                 const char* lmFont_Text,
                 double lmFont_Angle,
                 lmColor lmFont_Color)
```

### Function parameters

Parameter | Description |
--- | --- |
| [lmRectangle](Type-definitions#lmrectangle) lmScreen_Rectangle | A position on the screen for the text to be drawn. Sentences longer than a width of this rectangle will be wrapped to new lines, height of this rectangle is completely ignored and should be set to 0. |
| [lmFont](Type-definitions#lmfont)* lmFont_Pointer | A pointer to a font loaded by [lmFont_Load](Font#lmfont_load) function. |
| const char* lmFont_Text | The text to be drawn on the screen. |
| double lmFont_Angle | An angle measured in degrees with which the text will be drawn. |
| [lmColor](Type-definitions#lmcolor) lmFont_Color | A color value of the text. |

## lmDraw_Graphic

Use to draw a graphic on a screen.

### Syntax

```C
void lmDraw_Graphic(lmGraphic* lmGraphic_Pointer,
                    lmPoint lmScreen_Point)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmGraphic](Type-definitions#lmgraphic)* lmGraphic_Pointer | A pointer to the graphic loaded by [lmGraphic_Load](Graphics#lmgraphic_load) function or created by [lmGraphic_Copy](Graphics#lmgraphic_copy), [lmMap_Render](Map#lmmap_render) or [lmScreen_Shot](Screen#lmscreen_shot) function. |
| [lmPoint](Type-definitions#lmpoint) lmScreen_Point | A position on the screen for the graphic to be drawn. |


## lmDraw_GraphicEx

Use to draw a scaled, rotated or flipped graphic on a screen.

### Syntax

```C
void lmDraw_GraphicEx(lmGraphic* lmGraphic_Pointer,
                      lmRectangle lmScreen_Rectangle,
                      lmPoint lmGraphic_Point,
                      double lmGraphic_Angle,
                      lmFlip lmDraw_Flip)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmGraphic](Type-definitions#lmgraphic)* lmGraphic_Pointer | A pointer to the graphic loaded by [lmGraphic_Load](Graphics#lmgraphic_load) function or created by [lmGraphic_Copy](Graphics#lmgraphic_copy), [lmMap_Render](Map#lmmap_render) or [lmScreen_Shot](Screen#lmscreen_shot) function. |
| [lmRectangle](Type-definitions#lmrectangle) lmScreen_Rectangle | A position on the screen and dimensions of the graphic to be drawn. |
| [lmPoint](Type-definitions#lmpoint) lmGraphic_Point | A rotation point of the graphic. |
double lmGraphic_Angle | An angle measured in degrees with which the graphic will be drawn. |
| [lmFlip](Enumerations#lmflip) lmDraw_Flip | Flip kinds OR'd together. |

