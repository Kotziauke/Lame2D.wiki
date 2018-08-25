## Table of contents

* [Introduction](Installing#introduction)
* [Setting up SDL2](Installing#setting-up-sdl2)
* [Including Lame2D](Installing#including-lame2d)


## Introduction

This page will guide you on how to setup SDL2 and Lame2D from scratch. 

If you want to manually setup everything by yourself. However, you may just want to download a premade [Visual Studio 2017 project](https://github.com/Kotziauke/Lame2D/releases) with everything configured and ready to use!


## Setting up SDL2

Following steps describe an installation process of SDL2 in Visual Studio 2017 under Windows 10. For other IDEs or OSes, please follow [Lazo Foo's](http://lazyfoo.net/contact.php) tutorial on setting up [SDL](http://lazyfoo.net/tutorials/SDL/01_hello_SDL/index.php) and [extension libraries](http://lazyfoo.net/tutorials/SDL/06_extension_libraries_and_loading_other_image_formats/index.php).

1. Download VC development libraries of [SDL2](https://www.libsdl.org/download-2.0.php), [SDL_ttf](https://www.libsdl.org/projects/SDL_ttf/), [SDL_image](https://www.libsdl.org/projects/SDL_image/) and [SDL_mixer](https://www.libsdl.org/projects/SDL_mixer/), and unpack them somewhere on your hard drive, for example in `C:\SDL2`.

2. Launch Visual Studio and create an empty Visual C++ project (you will find it under _General_ branch).  

3. Right click on _Source Files_ in the _Solution Explorer_, select _Add_ > _New Item..._, choose _C++ File_, name it as you wish but change the file extension from _.cpp_ to _.c_.

4. Open project properties by clicking _Project_ > _(name) Properties..._ from the menu bar.

5. Set _Configuration_ to _All Configurations_ and _Platform_ to _All Platforms_ (if you see a message like _There are no property pages for the selection_ then close and reopen the project properties window), then:

   * expand _C/C++_ > _Advanced_ and set _Compile As_ to _Compile as C Code (/TC)_,

   * expand _C/C++_ > _General_, edit _Additional Include Directories_ and enter paths to _include_ directories from archives you unpacked, for example:  
   `C:\SDL2\SDL2-2.0.8\include`  
   `C:\SDL2\SDL2_ttf-2.0.14\include`  
   `C:\SDL2\SDL2_image-2.0.3\include`  
   `C:\SDL2\SDL2_mixer-2.0.2\include`.

6. Set _Configuration_ to _All Configurations_ and _Platform_ to _Win32_, then:

   * expand _Linker_ > _General_, edit _Additional Library Directories_ and enter paths to _lib\x86_ directories from archives you unpacked, for example:  
   `C:\SDL2\SDL2-2.0.8\lib\x86`  
   `C:\SDL2\SDL2_ttf-2.0.14\lib\x86`  
   `C:\SDL2\SDL2_image-2.0.3\lib\x86`  
   `C:\SDL2\SDL2_mixer-2.0.2\lib\x86`.

6. Set _Configuration_ to _All Configurations_ and _Platform_ to _x64_, then:

   * expand _Linker_ > _General_, edit _Additional Library Directories_ and enter paths to _lib\x64_ directories from archives you unpacked, for example:  
   `C:\SDL2\SDL2-2.0.8\lib\x64`  
   `C:\SDL2\SDL2_ttf-2.0.14\lib\x64`  
   `C:\SDL2\SDL2_image-2.0.3\lib\x64`  
   `C:\SDL2\SDL2_mixer-2.0.2\lib\x64`.

8. Set _Configuration_ to _All Configurations_ and _Platform_ to _All Platforms_, then:

   * expand _Linker_ > _Input_, edit _Additional Dependencies_ and enter the following:  
   `SDL2.lib`  
   `SDL2main.lib`  
   `SDL2_ttf.lib`  
   `SDL2_image.lib`  
   `SDL2_mixer.lib`.

13. Put following DLLs from downloaded archives in the same directory as your build (respectively for the x86 and x64):  
   `libfreetype-6.dll`  
   `libmpg123-0.dll`  
   `libpng16-16.dll`  
   `SDL2.dll`  
   `SDL2_image.dll`  
   `SDL2_mixer.dll`  
   `SDL2_ttf.dll`  
   `zlib1.dll` (both SDL_ttf and SDL_image come with this DLL, use newer one).

14. At this point you may want to ensure that you did everything right, try building [this example from Lazy Foo](http://lazyfoo.net/tutorials/SDL/01_hello_SDL/index2.php) to check if SDL2 throws any linking errors.


## Including Lame2D

Following steps are also directed towards Visual Studio 2017 users. If you are using another IDE or OS, just add _Lame2D.h_ and _Lame2D.c_ files from [the latest source code of Lame2D](https://github.com/Kotziauke/Lame2D/releases) to your project and look up on how to change an icon of your program as well as on how to make it DPI aware.

1. Download [the latest source code of Lame2D](https://github.com/Kotziauke/Lame2D/releases) and unpack it to the same directory as your project.

2. Rright click on _Header Files_ in _Solution Explorer_, select _Add_ > _Existing Item..._ and choose a _Lame2D.h_ file, do the same for a _Lame2D.c_ file by right clicking on _Source Files_ and selecting _Add_ > _Existing Item..._.

3. Select _Project_ > _Add Resource_ from the menu bar, ckick _Import..._, change a file extension to _Icon Files (*.ico)_ and find a _Lame2D.ico_ file.

4. Open project properties by clicking _Project_ > _(name) Properties..._ from the menu bar.

5. Set _Configuration_ to _Release_ and _Platform_ to _All Platforms_, then:

   * expand _C/C++_ > _Code Generation_ and set _Runtime Library_ to _Multi-threaded (/MT)_,

   * expand _Linker_ > _System_ and set _SubSystem_ to _Windows (/SUBSYSTEM:WINDOWS)_.

6. Set _Configuration_ to _Debug_ and _Platform_ to _All Platforms_, then:

   * expand _C/C++_ > _Code Generation_ and set _Runtime Library_ to _Multi-threaded Debug (/MTd)_,

   * expand _Linker_ > _System_ and set _SubSystem_ to _Console (/SUBSYSTEM:CONSOLE)_.

7. Set _Configuration_ to _All Configurations_ and _Platform_ to _All Platforms_, then:

   * expand _C/C++_ > _Preprocessor_, edit _Preprocessor Definitions_ and enter the following:  
   `_CRT_SECURE_NO_WARNINGS`,

   * expand _Manifest Tool_ > _Input and Output_ and set _DPI Awareness_ to _Per Monitor High DPI Aware_.

8. Copy an example code from the [readme](https://github.com/Kotziauke/Lame2D/blob/master/README.md), build and check if everything works.

