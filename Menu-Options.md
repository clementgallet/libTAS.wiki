Here is a description of the different options of the tool

## Main Window

### Frames per second

You have to set a fps number prior to running a game. Many games accept any value and rely on the vsync parameter to either have to game running at fixed fps depending on the screen framerate, or uncapped fps. In this case, you can set the value you want, and libtas will simulate an activated vsync with the corresponding framerate. It means that the time will advance by exactly 1/fps seconds after each screen draw.

Some games are build with a constant framerate in mind, and setting another fps value will trigger abnormal results (like duplicate frames). In this case, it is possible to guess the intended game framerate by setting fps to 0. This will deactivate the deterministic timer, meaning that the game will access the real system time. Then, you can run the game and look at the obtained fps value. This mode is not meant to be used for TASing, because it makes inputs recording non-deterministic.

### System Time

The System Time is the time that is accessed by the game. It can be set before starting the game to have different starting times. Because system time is often use as a seed to a random number generator, setting this value can affect the random behaviors in the game. This is why initial system time is stored in movie files. When the game has started, this value shows the current time that the game has access to.

## File

### Executable Options

When the game requires to be run from a specific working directory, the `Run path` field must be set to that directory. Also, if the game is bundled with its own shared libraries, you probably want to add that library directory path to `Library path` field

## Movie

### Input Editor

Opens a window showing the inputs of the playing movie. The first column shows the frame number and each subsequent column indicates the value of each single input present in the movie. For binary inputs (keys, mouse buttons, controller buttons), each cell indicates if that input was pressed at the corresponding frame, and it is possible to toggle that input by left-clicking on it. For analog inputs (mouse coordinates, controller axes), each cell indicates the value of the input at the corresponding frame, and it is possible to modify the value by double-clicking on it. However, it is not possible to edit an input before the current frame (past inputs).

It is possible to change the label of an input, or to add an input column by right-clicking on a column header. Also, it is possible to insert, delete or clear frames by right-clicking on a cell.

When the input editor is opened, the savestates work a bit differently. When in recording mode, if you load a savestate, it will load the entire movie even past the current frame of the savestate.

## Video

### Virtual screen resolution

This option allows to simulates a monitor that only supports the specified resolution, so that games may conform with this setting and display at the specified resolution. This is useful to encode movies at a higher resolution than the monitor resolution.

### Force software rendering

This option force the OpenGL device driver Mesa 3D to use its software implementation of OpenGL (llvmpipe) to run the game. While this make the game much slower, it is usually required to be able to use savestates. Indeed, the state of the GPU cannot be easily accessed and stored into savestates by the tool, thus savestates are incomplete and may crash the game. When using Mesa's software implementation, all of the graphic pipeline is done by the cpu and can be stored in the savestate.

You must be using Mesa 3D to be able to use this option, which usually means that you must be using the free driver for you GPU (e.g. `nouveau` for nvidia GPUs or `radeon` for ATI/AMD CPUs)

### Add performance flags to software rendering

When software rendering is on, you can check some performance flags for llvmpipe driver to skip some steps in the rendering pipeline, which can gives a small performance boost.

### On-screen Display (OSD)

Displays some information on the game screen such as framecount, inputs and notifications. The placement of those texts can be modified, and can be displayed in the encode video.

## Runtime

### Time tracking

Some game expects, at some point, the time to advance, and wait in a loop, querying the time constantly until the time has advanced enough. However, we only advance time during a frame boundary, triggered by a screen display call. To avoid this softlock, we can let the time advance after a threshold number of calls from the same time-querying function. If the game softlock instantly at startup, you can try to check items starting by the ones in `Main thread` to see if it solved the problem. Then try checking in `Secondary threads` if it didn't solved the problem. If you managed to make the game to run, find the minimal set of items to check (usually only one), because these settings affect sync and stability. Checking functions in `Main thread` affects sync, but the game should run deterministically if the settings are not modified. However, checking functions in `Secondary threads` is making the game to be non-deterministic.

### Savestates

The `Incremental savestates` option allows to take advantage of the recent [soft-dirty bit](https://lwn.net/Articles/546966/) pushed by [CRIU](https://criu.org) project, which can track which memory pages have been written to. When the first savestate is triggered, a complete memory dump is performed (like a regular savestate), but the soft-dirty bit is cleared. If another savestate is performed, only the memory pages that were modified since are saved, leading to lightweight savestates. However, to be effective, this option requires the user to make the first savestate as late as possible.

It is also possible to store savestates in RAM. This is good for users that don't have an SSD, but no check is performed if there is enough remaining memory when savestating.

### Save screen

This setting controls the option of storing the game screen in memory. It unlocks a few features:

* When doing a savestate, the game screen is stored inside it. When the savestate is loaded, the game screen is refreshed with the image stored inside the savestate
* When you hide the game window with another window, the tool issues an expose message to the game to refresh the screen
* When the game is paused, you can preview the inputs you are pressing on the game screen if you have enabled `Video > OSD > Inputs`

For now, this functionality does not work in some games. If you see a black screen when one of the above scenarios occurs, you may want to turn it off.

### Backup savefiles in memory

This option aims at preventing the game to save in savefiles. This is useful to keep the same state of the game whenever you load a savestate or you quit and restart the game. To enable that, libtas detects if the game opens a regular file in write mode, and instead opens a virtual file in memory with a copy of the content of the actual file. The game does not notice it and uses regular file commands (e.g. read, write, seek) on it. Because this virtual file is in memory, it is saved inside savestates and is recovered when loading a savestate. Also, when the game is closed, all the modifications in the virtual file are lost.

## Tools

### Configure Encode

Video encode is configured in this window. The program offers some audio and video codecs as dropdown menu, which fills the corresponding ffmpeg options, but you can manually modify the options to be send to ffmpeg. Also, the container is determined from the file extension (e.g. name your video `encode.mkv` will use the Matroska container).

### Ram Search

There is a rudimentary Ram Search feature implemented. To start a new search, you need to:

1. Check the memory regions you want to include. In the most common case, you will want to only include `Heap` and `Anon RW Mapping` which are the two regions of dynamically allocated read/write memory.

2. Choose `Unknown/Previous Value` if you don't want to filter the results, or `Specific Value` if you want to filter base on a comparison to a specific value. In that case, fill the value and the operator above. Be careful that the allocated memory can be very big in some games, so whenever possible, filter the results for a new search. Also, try to filter the value `0` because a non-negligible part of memory contains zeros. If too many results are retained, the program will **crash**

3. Choose the type of variable to search for, and how it will be displayed

4. Press `New`

Then, for more filtering, set the appropriate parameters and press `Search`. If you find a result that you want to keep, you can select the row and press `Add Watch`. You will be able to save the address and apply a label. Then, the saved addresses are available in the `Ram Watch` menu.