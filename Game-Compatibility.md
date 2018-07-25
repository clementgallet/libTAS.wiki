LibTAS has been initially developed to support games that are using [Simple DirectMedia Layer](https://www.libsdl.org/) (SDL) for rendering (both software and OpenGL rendering). SDL is a cross-platform library for developing games. It is used in many commercial Linux games, either directly, or by using a high level framework that uses SDL as an intermediate layer. This includes [FNA](https://fna-xna.github.io/), a reimplementation of Microsoft XNA, or [Chowdren](http://mp2.dk/chowdren/), a cross-platform runtime for Clickteam Fusion games.

There has been some development to handle low-level rendering to support more games, but this hasn't been much tested. Some Unity games like Teslagrad seem to work fine.

Also, Steam games does not currently work, because Steam is messing with our code injection. So a drm-free version should be used, except if the [game is or can be made drm-free](http://steam.wikia.com/wiki/List_of_DRM-free_games)

### Rendering

LibTAS supports SDL1 software rendering, SDL2 software and OpenGL rendering, and low-level GLX (OpenGL) rendering.

### Inputs

Supported inputs are:
* Keyboard: SDL1, SDL2 and Xlib
* Mouse: SDL1, SDL2 and Xlib
* Joystick: SDL1, SDL2, jsdev module (reading /dev/input/jsX) and evdev module (reading /dev/input/eventX)

### Audio

Audio playback needs to be controlled for a correct playback when game is paused, and for audio dumping. Audio sources are intercepted from the audio library calls made by the game, and are mixed together by libtas and played back at frame boundaries. The currently supported high-level audio libraries are SDL1 Audio, SDL2 Audio and OpenAL. Also, low-level ALSA and PulseAudio Simple APIs are supported, so that other high-level libraries (like FMOD) are still working.

## Some supported games

* Raw SDL1/OpenGL games: Braid
* Raw SDL2 games: VVVVVV
* Raw SDL2/OpenGL games: Braid, Dustforce, Limbo (x86 only), Shovel Knight, SteamWorld Dig (x86 only), Super Hexagon, Super Meat Boy, Volgarr (x86 only), SteamWorld Dig 2, The End Is Nigh, 
* [FNA](http://www.flibitijibibo.com/index.php?page=Portfolio/Tools#01_FNA.txt) games
* [Chowdren](http://mp2.dk/chowdren/) games
