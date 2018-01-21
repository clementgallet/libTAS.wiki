Here is a description of the different options of the tool

## File

### Executable Options

When the game requires to be run from a specific working directory, the `Run path` field must be set to that directory. Also, if the game is bundled with its own shared libraries, you probably want to add that library directory path to `Library path` field

## Video

### Force software rendering

This option force the OpenGL device driver Mesa 3D to use its software implementation of OpenGL (llvmpipe) to run the game. While this make the game much slower, it is usually required to be able to use savestates. Indeed, the state of the GPU cannot be easily accessed and stored into savestates by the tool, thus savestates are incomplete and may crash the game. When using Mesa's software implementation, all of the graphic pipeline is done by the cpu and can be stored in the savestate.

You must be using Mesa 3D to be able to use this option, which usually means that you must be using the free driver for you GPU (e.g. `nouveau` for nvidia GPUs or `radeon` for ATI/AMD CPUs)

### Add performance flags to software rendering

When software rendering is on, you can check some performance flags for llvmpipe driver to skip some steps in the rendering pipeline, which can gives a small performance boost:

* `texmem`: minimize texture cache footprint
* `no_mipmap`: MIP_FILTER_NONE always
* `no_linear`: FILTER_NEAREST always
* `no_mip_linear`: MIP_FILTER_LINEAR ==> _NEAREST
* `no_tex`: sample white always
* `no_blend`: disable blending
* `no_depth`: disable depth buffering entirely
* `no_alphatest`: disable alpha testing

## Runtime

### Time tracking

Some game expects, at some point, the time to advance, and wait in a loop, querying the time constantly until the time has advanced enough. However, we only advance time during a frame boundary, triggered by a screen display call. To avoid this softlock, we can let the time advance after a threshold number of calls from the same time-querying function. If the game softlock instantly at startup, you can try to check items starting by the ones in `Main thread` to see if it solved the problem. Then try checking in `Secondary threads` if it didn't solved the problem. If you managed to make the game to run, find the minimal set of items to check (usually only one), because these settings affect sync and stability. Checking functions in `Main thread` affects sync, but the game should run deterministically if the settings are not modified. However, checking functions in `Secondary threads` is making the game to be non-deterministic.

### Savestates

The `Ignore memory segments` menu contains what kind of memory segments to exclude from the savestates. By default, you would want to check everything so that savestates have a smaller size. If you encounter frequent crashes during state loading, you can try to uncheck items to save more into savestates.

### Save screen

This setting controls the option of storing the game screen in memory. It unlocks a few features:

* When doing a savestate, the game screen is stored inside it. When the savestate is loaded, the game screen is refreshed with the image stored inside the savestate
* When you hide the game window with another window, the tool issues an expose message to the game to refresh the screen
* When the game is paused, you can preview the inputs you are pressing on the game screen if you have enabled `Video > OSD > Inputs`

For now, this functionality does not work in some games. If you see a black screen when one of the above scenarios occurs, you may want to turn it off.

### Backup savefiles in memory

This option aims at preventing the game to save in savefiles. This is useful to keep the same state of the game whenever you load a savestate or you quit and restart the game. To enable that, libtas detects if the game opens a regular file in write mode, and instead opens a virtual file in memory with a copy of the content of the actual file. The game does not notice it and uses regular file commands (e.g. read, write, seek) on it. Because this virtual file is in memory, it is saved inside savestates and is recovered when loading a savestate. Also, when the game is closed, all the modifications in the virtual file are lost.