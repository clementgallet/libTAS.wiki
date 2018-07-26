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

| Game  | Arch | Engine/Framework | Sound | Status | Comments |
| ----- | ---- | ---------------- | ----- | ------ | -------- |
| Bastion | 64 | FNA | FMOD | softlock at splashscreen | |
| Braid | 32/64 | SDL1 or SDL2     | SDL Audio | working | Offset between system and game cursor |
| Celeste | 32/64 | FNA/SDL2 | FMOD | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent softlocks, variable loading times |
| Dead Cells | 64 | Heaps/SDL2 | OpenAL | working | Needs `Time tracking > Main thread > gettimeofday()` to prevent softlocks, randomness not controlled |
| Dustforce | 32/64 | SDL2 | OpenAL | working | |
| FEZ | 32/64 | FNA/SDL2 | OpenAL | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent softlocks |
| Freedom Planet | 32/64 | Chowdren/SDL2 | OpenAL | working | |
| Faster Than Light | 32/64 | None? | BASS | crash at startup | ALSA function not hooked |
| Guacamelee | 32 | SDL2 | FMOD | softlock at splashscreen | |
| Hyper Light Drifter | 32 | GM:S | GM:S? | working | Relies on `Time tracking > Main thread > clock_gettime()` for frame advance |
| Hollow Knight | 64 | Unity | Unity? | working | Audio not supported |
| Hotline Miami | 32 | Qt5 | OpenAL | instable | Common freezes, relies entirely on time hack, rendering thread is not main thread (thanks Qt...)! |
| Limbo | 32 | SDL2 | SDL Audio | working | Needs `Time tracking > Main thread > SDL_GetPerformanceCounter()` to prevent a softlock at startup |
| Metal Slug | 64 | SDL2 | SDL Audio | working | |
| Owlboy | 32/64 | FNA/SDL2 | OpenAL | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent softlocks |
| Papers Please | 32 | OpenFL | ?? | softlocks at startup | Uses SDL Timer which is not supported |
| Rogue Legacy | 32/64 | FNA/SDL2 | OpenAL | crash at startup | Crash at audio buffer init |
| Shovel Knight | 32/64 | SDL2 | FMOD | working | |
| SteamWorld Dig | 32 | None | OpenAL | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent a softlock at startup |
| SteamWorld Dig 2 | 64 | SDL2 | OpenAL | working | Needs `Time tracking > Main thread > SDL_GetPerformanceCounter()` to prevent a softlock at startup, variable loading times |
| Super Hexagon | 32/64 | SDL2 | OpenAL | working | |
| Super Meat Boy | 32/64 | SDL2 | OpenAL | working | |
| Teslagrad | 64 | Unity | Unity? | working | |
| The End Is Nigh | 32/64 | SDL2 | OpenAL | working | Variable splash screen time |
| TowerFall Ascension | 32/64 | FNA/SDL2 | OpenAL | working | Needs `Time tracking > Main thread > clock_gettime()` to prevent softlocks |
| Undertale | 32 | GM:S | GM:S? | working | Relies on `Time tracking > Main thread > clock_gettime()` for frame advance |
| Volgarr | 32 | SDL2 | SDL Audio | working | Needs `-vsync=2` to get consistant startup. Variable loading time between levels, removed by a game setting |
| VVVVVV | 32/64 | SDL2 | SDL Audio | working | fps is 1000/34, letterbox mode forces 320x240 because logical size is not supported |
