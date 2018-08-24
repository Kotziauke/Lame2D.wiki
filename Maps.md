## Table of contents

* [lmMap_Load](Maps#lmmap_load)
* [lmMap_GetTile](Maps#lmmap_gettile)
* [lmMap_SetTile](Maps#lmmap_settile)
* [lmMap_Render](Maps#lmmap_render)
* [lmDestroy_Map](Maps#lmdestroy_map)


## lmMap_Load

Use to load a map from a file.

### Syntax

```C
lmMap* lmMap_Load(const char* lmMap_File,
                  lmSize lmMap_Size)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| const char* lmMap_File | A path to the _CSV_ file. |
| [lmSize](Type-definitions#lmsize) lmMap_Size | A size of the map measured in tiles. |

### Return value

Function returns a [lmMap](Type-definitions#lmmap) pointer to the loaded map.

### Remarks

Do not forget to destroy such a map using [lmDestroy_Map](Maps#lmdestroy_map) function.


## lmMap_GetTile

Use to get a tile value from a given position on a map.

### Syntax

```C
int lmMap_GetTile(lmMap* lmMap_Pointer,
                  lmPoint lmMap_Point)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmMap](Type-definitions#lmmap)* lmMap_Pointer | A pointer to the map loaded by [lmMap_Load](Maps#lmmap_load) function. |
| [lmPoint](Type-definitions#lmpoint) lmMap_Point | The position on the map to get the tile value from. |

### Return value

Function returns the tile value from the given position on the map.

### Remarks

Function returns -1 when the given position does not belong to the map.


## lmMap_SetTile

Use to set a tile on a given position on a map to a given value.

### Syntax

```C
void lmMap_SetTile(lmMap* lmMap_Pointer,
                   lmPoint lmMap_Point,
                   unsigned int lmMap_Tile);
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmMap](Type-definitions#lmmap)* lmMap_Pointer | A pointer to the map loaded by [lmMap_Load](Maps#lmmap_load) function. |
| [lmPoint](Type-definitions#lmpoint) lmMap_Point | The position on the map to set the tile value. |
| unsigned int lmMap_Tile | The new value of the tile. |

### Remarks

Passing the position which does not belong to the map is handled.


## lmMap_Render

Use to render a map with a given tileset to a graphic.

### Syntax

```C
lmGraphic* lmMap_Render(lmMap* lmMap_Pointer,
                        lmGraphic* lmGraphic_Pointer,
                        lmSize lmTile_Size)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmMap](Type-definitions#lmmap)* lmMap_Pointer | A pointer to the map loaded by [lmMap_Load](Maps#lmmap_load) function. |
| [lmGraphic](Type-definitions#lmgraphic)* lmGraphic_Pointer | A pointer to the tileset graphic loaded by [lmGraphic_Load]| (Graphics#lmgraphic_load) function or created by [lmGraphic_Copy](Graphics#lmgraphic_copy), [lmMap_Render](Map#lmmap_render) or [lmScreen_Shot](Screen#lmscreen_shot) function. |
| [lmSize](Type-definitions#lmsize) lmTile_Size | A size of a single tile measured in pixels. |

### Return value

Function returns a [lmGraphic](Type-definitions#lmgraphic) pointer to the rendered graphic.

### Remarks

Do not forget to destroy such a graphic using [lmDestroy_Graphic](Graphics#lmdestroy_graphic) function. 


## lmDestroy_Map

Use to destroy a map.

### Syntax

```C
void lmDestroy_Map(lmMap* lmMap_Pointer)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmMap](Type-definitions#lmmap)* lmMap_Pointer | A pointer to the map loaded by [lmMap_Load](Maps#lmmap_load) function. |

### Remarks

This function sets the given pointer to NULL, passing NULL is also handled.

