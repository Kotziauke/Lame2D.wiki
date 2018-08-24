## No precompiled release

Lame2D is temporarily released without precompiled _LIB_ and _DLL_ libraries. This is due to an issue with a SDL2's redefinition of a default entry point which causes undefined reference errors during further linking. This issue will be addressed in the future.


## Graphical artefacts when resizing the window

This issue is related to SDL as it becomes unresponsive until a user releases the mouse button. This is also the same reason why the screen rescales only after finishing the resize.


## Framerate is not consistent

This is due to an inaccuracy of a [SDL_Delay](https://wiki.libsdl.org/SDL_Delay) function which depends on a will of the operating system on when to wake up the sleeping process.


## None error checking

Please refer to the repository name for further explanation.

