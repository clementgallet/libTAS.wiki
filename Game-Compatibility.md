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
| Game | Framework | Status | Comments |
| ---- | --------- | ------ | -------- |
| Antichamber         | Unreal Engine | crash at startup | |
| Bastion             | FNA           | softlock at splashscreen | |
| Braid               | SDL1 or SDL2  | working | Offset between system and game cursor |
| Celeste             | FNA/SDL2      | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent softlocks, variable loading times |
| Dead Cells          | Heaps/SDL2    | working | Needs `Time tracking > Main thread > gettimeofday()` to prevent softlocks, randomness not controlled |
| Dustforce           | SDL2          | working | |
| FEZ                 | FNA/SDL2      | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent softlocks |
| Freedom Planet      | Chowdren/SDL2 | working | |
| Faster Than Light   | None?         | crash at startup | ALSA function not hooked |
| Guacamelee          | SDL2          | softlock at splashscreen | |
| Hyper Light Drifter | GM:S          | working | Relies on `Time tracking > Main thread > clock_gettime()` for frame advance |
| Hollow Knight       | Unity         | working | Audio not supported |
| Hotline Miami       | Qt5           | instable | Common freezes, relies entirely on time hack, rendering thread is not main thread (thanks Qt...)! |
| Jazzpunk            | Unity         | working | Mouse movement uses warp and is not usable |
| Limbo               | SDL2          | working | Needs `Time tracking > Main thread > SDL_GetPerformanceCounter()` to prevent a softlock at startup |
| Mari0               | LÖVE/SDL2     | working | |
| Metal Slug          | SDL2          | working | |
| Osmos               | ???           | working | Needs `Time tracking > Main thread > gettimeofday()` to prevent softlocks |
| Owlboy              | FNA/SDL2      | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent softlocks |
| Papers Please       | OpenFL        | softlocks at startup | Uses SDL Timer which is not supported |
| Rogue Legacy        | FNA/SDL2      | crash at startup | Crash at audio buffer init |
| Shovel Knight       | SDL2          | working | |
| SteamWorld Dig      | None          | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent a softlock at startup |
| SteamWorld Dig 2    | SDL2          | working | Needs `Time tracking > Main thread > SDL_GetPerformanceCounter()` to prevent a softlock at startup, variable loading times |
| Super Hexagon       | SDL2          | working | |
| Super Meat Boy      | SDL2          | working | |
| Teslagrad           | Unity         | working | |
| The End Is Nigh     | SDL2          | working | Variable splash screen time |
| TowerFall Ascension | FNA/SDL2      | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent softlocks |
| Undertale           | GM:S          | working | Relies on `Time tracking > Main thread > clock_gettime()` for frame advance |
| Volgarr             | SDL2          | working | Needs `-vsync=2` to get consistant startup. Variable loading time between levels, removed by a game setting |
| VVVVVV              | SDL2          | working | fps is 1000/34, letterbox mode forces 320x240 because logical size is not supported |
