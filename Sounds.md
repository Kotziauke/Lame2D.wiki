## Table of contents

* [lmSound_Load](Sounds#lmsound_load)
* [lmSound_Control](Sounds#lmsound_control)
* [lmDestroy_Sound](Sounds#lmdestroy_sound)


## lmSound_Load

Use to load a sound from a file.

### Syntax

```C
lmSound* lmSound_Load(const char* lmSound_File)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| const char* lmSound_File | A path to the _WAV_ file. |

### Return value

Function returns a [lmSound](Type-definitions#lmsound) pointer to the loaded sound.

### Remarks

Do not forget to destroy such a sound using [lmDestroy_Sound](Sounds#lmdestroy_sound) function.


## lmSound_Control

Use to play, pause, resume or stop a sound.

### Syntax

```C
void lmSound_Control(lmSound* lmSound_Pointer,
                     lmAction lmSound_Action,
                     int lmSound_Fade,
                     lmBool lmSound_Loop)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmSound](Type-definitions#lmsound)* lmSound_Pointer | A pointer to the sound loaded by [lmSound_Load](Sounds#lmsound_load) function. |
| [lmAction](Enumerations#lmaction) lmSound_Action | A playback action. |
| int lmSound_Fade | A number of miliseconds to fade in or fade out the sound, pass 0 to do not use this effect. |
| [lmBool](Enumerations#lmbool) lmSound_Loop | Pass [lmTrue](Enumerations#lmbool) to loop the sound, otherwise pass [lmFalse](Enumerations#lmbool). |

### Remarks

The fade effect only affects [lmAction_Play](Enumerations#lmaction) and [lmAction_Stop](Enumerations#lmaction) actions. When using this function for [lmAction_Pause](Enumerations#lmaction) or [lmAction_Resume](Enumerations#lmaction) actions, the lmSound_Fade parameter should be set to 0.

lmSound_Loop should be set to [lmFalse](Enumerations#lmbool) when using this function for actions other than [lmAction_Play](Enumerations#lmaction).

## lmDestroy_Sound

Use to destroy a sound.

### Syntax

```C
void lmDestroy_Sound(lmSound* lmSound_Pointer)
```

### Function parameters

| Parameter | Description |
| --- | --- |
| [lmSound](Type-definitions#lmsound)* lmSound_Pointer | A pointer to the sound loaded by [lmSound_Load](Sounds#lmsound_load) function. |

### Remarks

This function sets the given pointer to NULL, passing NULL is also handled.

Destroying an actively playing sound is safe.

