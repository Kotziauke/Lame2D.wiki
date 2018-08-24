## Table of contents

* [lmInit](General#lminit)
* [lmQuit](General#lmquit)


## lmInit

Use to initialize Lame2D and show a window.

### Syntax

```C
void lmInit(const char* lmWindow_Title,
            lmSize lmWindow_Size,
            lmColor lmWindow_Background,
            lmSize lmScreen_Size,
            unsigned int lmScreen_FrameRate)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| const char* lmWindow_Title | A title of the window. |
| [lmSize](Type-definitions#lmsize) lmWindow_Size | A size of the window (minus the title bar and borders). |
| [lmColor](Type-definitions#lmcolor) lmWindow_Background | A background color of the window. |
| [lmSize](Type-definitions#lmsize) lmScreen_Size | A size of a screen. |
| unsigned int lmScreen_FrameRate | A number of frames per second. |

### Remarks

This must be the first Lame2D function you call.

You can set a video mode to a fullscreen by calling a [lmWindow_SetMode](Window#lmwindow_setmode) function.

## lmQuit

Use to terminate Lame2D.

```C
void lmQuit(void)
```

### Remarks

You must not call any Lame2D functions after terminating.

