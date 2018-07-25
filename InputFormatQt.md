The tool records inputs into a movie file which has a `.ltm` extension. It is actually a `tar.gz` archive which contains two text files. The first one is `config.ini`, containing all meta-data of the movie file. It consists of a list of key/value pairs. Here is an example of such a file, with added comments:
```
[General]
game_name=SuperMeatBoy ; name of the game executable
frame_count=81 ; frame count of the movie file
framerate_num=60 ; numerator of the number of frames per second
framerate_den=1 ; denominator of the number of frames per second
authors=me ; authors of the movie
initial_time_nsec=0 ; number of nanoseconds of the initial system time
initial_time_sec=0 ; number of seconds of the initial system time
keyboard_support=true ; are keyboard inputs sent to the game
libtas_major_version=1
libtas_minor_version=1
libtas_patch_version=0
mouse_support=true ; are mouse inputs sent to the game
nb_controllers=0 ; up to 4 controllers are supported
rerecord_count=0

; The following values affect sync. These values are related to a time hack:
; Some game expects the time to advance, and wait in a loop, querying the time
; constantly until the time has advanced enough. However, we only advance time
; during a frame boundary, triggered by a screen display call.
; To avoid this softlock, we let the time advance after a threshold number of
; calls from the same time-querying function. The values below are the
; threshold values for each time-querying function. A value of -1 means we
; never advance time.
; Moreover, we make a difference between the main thread (= rendering thread)
; calling these functions and other threads. While enabling this hack on
; the main thread affects sync, the game still runs deterministically if values
; are unchanged. However, enabling this hack on other threads make the replays
; non-deterministic.

[mainthread_timetrack]
clock=-1
clock_gettime=-1
gettimeofday=-1
sdl_getperformancecounter=-1
sdl_getticks=-1
time=-1

[secondarythread_timetrack]
clock=-1
clock_gettime=-1
gettimeofday=-1
sdl_getperformancecounter=-1
sdl_getticks=-1
time=-1
```

The second file is the `inputs` text file. In this file, each line that starts with the character `|` is an input frame.
The content of one line depends on the three settings `keyboard_support`, `mouse_support` and `nb_controllers` above.

If `keyboard_support=1`, a list of Xlib KeySym (u32) values of each pressed key is appended to the line. They are encoded into an hex string and separated by the `:` character. The list ends with the `|` character.

If `mouse_support=1`, mouse inputs in the format: `xpos:ypos:12345` are appended to the line. `xpos` and `ypos` are x and y coordinates of the pointer (i32) in decimal strings (can be negative). This is followed by 5 characters which are either a digit if the corresponding mouse button is pressed, or the character `.`. When decoding the file, the code only checks if the character is a `.` or not. The list ends with the `|` character.

For each controller from 1 to `nb_controllers`, the corresponding controller inputs is appended to the line, in the format: `axis_left_x:axis_left_y:axis_right_x:axis_right_y:trigger_left:trigger_right:ABXYbgs()[]udlr`. The first 6 values are the axis values (i16) encoded in decimal strings. Then each character is either a button character or `.`, indicating if the corresponding button was pressed or not. The order of the buttons are:
- `A`, `B`, `X`, `Y` buttons
- back (`b`), guide (`g`) and start (`s`) buttons
- left stick (`(`) and right stick (`)`)
- left shoulder (`[`) and right shoulder (`]`)
- dpad up (`u`), down (`d`), left (`l`) and right (`r`)

Each controller inputs end with the `|` character.
