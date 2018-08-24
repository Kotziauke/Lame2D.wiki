## Table of contents

* [lmMusic_Load](Music#lmmusic_load)
* [lmMusic_Control](Music#lmmusic_control)
* [lmDestroy_Music](Music#lmdestroy_music)


## lmMusic_Load

Use to load music from a file.

### Syntax

```C
lmMusic* lmMusic_Load(const char* lmMusic_File)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| const char* lmMusic_File | A path to the _MP3_ file. |

### Return value

Function returns a [lmMusic](Type-definitions#lmmusic) pointer to the loaded music.

### Remarks

Do not forget to destroy such music using [lmDestroy_Music](Music#lmdestroy_music) function.


## lmMusic_Control

Use to play, pause, resume or stop music.

### Syntax

```C
void lmMusic_Control(lmMusic* lmMusic_Pointer,
                     lmAction lmMusic_Action,
                     int lmMusic_Fade,
                     lmBool lmMusic_Loop)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmMusic](Type-definitions#lmmusic)* lmMusic_Pointer | A pointer to the music loaded by [lmMusic_Load](Music#lmmusic_load) function. |
| [lmAction](Enumerations#lmaction) lmMusic_Action | A playback action. |
| int lmMusic_Fade | A number of miliseconds to fade in or fade out the music, pass 0 to not use this effect. |
| [lmBool](Enumerations#lmbool) lmMusic_Loop | Pass [lmTrue](Enumerations#lmbool) to loop the music, otherwise pass [lmFalse](Enumerations#lmbool). |

### Remarks

The fade effect only affects [lmAction_Play](Enumerations#lmaction) and [lmAction_Stop](Enumerations#lmaction) actions. When using this function for [lmAction_Pause](Enumerations#lmaction) or [lmAction_Resume](Enumerations#lmaction) actions, the lmMusic_Fade parameter should be set to 0.

lmMusic_Loop should be set to [lmFalse](Enumerations#lmbool) when using this function for actions other than [lmAction_Play](Enumerations#lmaction).

## lmDestroy_Music

Use to destroy music.

### Syntax

```C
void lmDestroy_Music(lmMusic* lmMusic_Pointer)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmMusic](Type-definitions#lmmusic)* lmMusic_Pointer | A pointer to the music loaded by [lmMusic_Load](Music#lmmusic_load) function. |

### Remarks

This function sets the given pointer to NULL, passing NULL is also handled.

Destroying actively playing music is safe.

