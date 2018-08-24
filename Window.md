## Table of contents

* [lmWindow_IsOpen](Window#lmwindow_isopen)
* [lmWindow_SetMode](Window#lmwindow_setmode)
* [lmWindow_Close](Window#lmwindow_close)


## lmWindow_IsOpen

Use to handle internal Lame2D events.

### Syntax

```C
lmBool lmWindow_IsOpen(void)
```

### Return value

Function returns [lmFalse](Enumerations#lmbool) when there was a close request either by the user or [lmWindow_Close](Window#lmwindow_close) call, otherwise returns [lmTrue](Enumerations#lmbool).

### Remarks

You should not omit this function as it will make your window not respond.


## lmWindow_SetMode

Use to set a video mode.

### Syntax

```C
void lmWindow_SetMode(lmBool lmWindow_Fullscreen)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmBool](Enumerations#lmbool) lmWindow_Fullscreen | Pass [lmTrue](Enumerations#lmbool) to go to a fullscreen mode or [lmFalse](Enumerations#lmbool) to go back to a window mode. |


## lmWindow_Close

Use to send a close request.

### Syntax

```C
void lmWindow_Close(void)
```

### Remarks

Your window will not be closed immediately, the close request will be handled during the next [lmWindow_IsOpen](Window#lmwindow_isopen) call.