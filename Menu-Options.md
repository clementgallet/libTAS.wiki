Here is a description of the different options of the tool

## File

### Executable Options

When the game requires to be run from a specific working directory, the `Run path` field must be set to that directory. Also, if the game is bundled with its own shared libraries, you probably want to add that library directory path to `Library path` field

## Video

### Force software rendering

This option force the OpenGL device driver Mesa 3D to use its software implementation of OpenGL (llvmpipe) to run the game. While this make the game much slower, it is usually required to be able to use savestates. Indeed, the state of the GPU cannot be easily accessed and stored into savestates by the tool, thus savestates are incomplete and may crash the game. When using Mesa's software implementation, all of the graphic pipeline is done by the cpu and can be stored in the savestate.

You must be using Mesa 3D to be able to use this option, which usually means that you must be using the free driver for you GPU (e.g. `nouveau` for nvidia GPUs or `radeon` for ATI/AMD CPUs)