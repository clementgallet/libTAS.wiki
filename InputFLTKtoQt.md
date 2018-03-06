To port an input file that was made with version 1.0.0 (or before) to version 1.1.0, you need to:
* rename the input file extension to `.tar.gz` and extract the archive
* rename the file `config.prefs` to `config.ini` and open the file
* rename sections `[.]` to `[General]`, `[./mainthread_timetrack]` to `[mainthread_timetrack]` and `[./secondarythread_timetrack]` to `[secondarythread_timetrack]`
* on parameters `keyboard_support` and `mouse_support`, change value `0` or `1` to the corresponding string `true` or `false`
* replace all `:` with `=`
* compress both files `config.ini` and `inputs` into a single `tar.gz` archive and rename the extension to `.ltm`