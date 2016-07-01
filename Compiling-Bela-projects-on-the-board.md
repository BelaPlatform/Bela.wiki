#  Compiling Bela projects on the board

While the [[browser-based IDE|Building Bela projects with the IDE]] is the recommended method to run your code on Bela, users can use the available shell scripts in order to interact with the board.
These scripts allow to access all the functions provided by the IDE and also a few more.

**Why would I want to use the shell scripts and why should I keep reading this lengthy page?** (any of the below)
* you want to use the Heavy compiler for PureData patches
* you want to use your favourite text editor instead of the one built into the IDE
* you want to improve your confidence with the terminal
* you want to be more efficient
* you want to automatize the building process (e.g.: re-compile when a file changes).
* you are a plain nerd

If you are still here, **what do you need?**

* a tiny bit of patience
* to be willing to go up a rewarding learning curve
* a terminal emulator

**What is a _terminal emulator_?**

The answer is [[too long|http://www.linusakesson.net/programming/tty/]].
Suffices to say: if you are on Mac or Linux you are ok, just "open a terminal". On Mac it will be spotlight, type terminal, hit enter. If you are on Linux, then you are not reading this paragraph anyhow.

If you are on **Windows** then you are in trouble, despite Satya is actively [[trying to help you|https://www.linux.com/news/bash-windows-what-does-it-mean]]. So, unless you are on Windows 10 Anniversary Update, you will need to install a terminal emulator and a toolkit that allows you to use ssh and some other basic shell tools. 
The shell scripts in this project have been tested with [[mingw|http://sourceforge.net/projects/mingw/]]. Other options are `cygwin` or Windows 10 Anniversary Update's bash. If you decide to install mingw, make sure you select the optional component `rsync` with it. Useful note, in case you need to paste code into the `mingw` terminal you have to right click on the terminal's title bar and navigate the menu to edit->paste.

**What else do I need?**

A copy of the Bela source code. You can get the latest version downloading this [[archive|https://github.com/BelaPlatform/Bela/archive/master.zip]]. Before proceeding, download it and unzip it on your desktop.

***

# The Bela scripts

If you got to this point, downloaded the Bela source code, and (if on Windows) installed a terminal emulator, but still you don't know how to use one, read the [[minimal introduction to the terminal|A minimal introduction to the use of the terminal]] before continuing.

A number of shell scripts are available in the `scripts/` folder that allow you to edit your C++ or Pd files on the host machine, copy them over to the BBB and have your project built on the BBB without the need to install any tools on your host. This way you can, e.g.: keep using your favourite text editor and feel a bit geek on the CLI.
You have to cd into the `scripts/` folder before running the scripts below.

## `update_board`

This script copies the core Bela files to the BeagleBone, REMOVING any previous files found at that location. This should be done before running any of the other build scripts in this directory.


### Arguments:

* *-b path* : changes the default path, which is otherwise ~/BeagleRT

### Usage:

````
update_board.sh [-b path]
````
Run it with
````
$ ./update_board.sh
````
You will be prompted with 
````
Warning: this script will DELETE any existing Bela files from your BeagleBone! Continue?
````
Press *y* to accept.


## `build_project.sh`

This script copies a directory of source files to the BeagleBone, compiles and runs it. The Bela core files should have first been copied over using the `update_board.sh` script supplied with Bela.
The source directory should contain at least one .c, .cpp or .S file.

### Arguments:

* *-n* : the executable will not be run after compiling.
* *-b path* : will change the local path on the BeagleBone where the Bela files are found (must match the one used for `update_board.ssh`.
* *-c* : passes command-line arguments to the Bela program; enclose the argument string in quotes.
* *-f* : runs the project in the foreground of the current terminal, within a screen session that can be detached later (ctrl-a ctrl-d to detach from the screen session).
* *-F*: runs the project in the foreground of the current terminal, without using screen

### Usage:

````
build_project.sh [-ncfF][-b path/to/Bela/on/BBB] path/to/project/files
````
````
$ ./build_project.sh projects/your_project_folder
````
you can list a mix of files and folders. These will be all copied to the ~/BeagleRT/source folder before compiling the project, e.g.:
````
$ build_project.sh projects/your_project_folder/render.cpp projects/your_project_folder/extras/
* will include the render.cpp file and all the files and folders in extras/
````


## `run_project.sh`

This script runs the most recently compiled Bela project on the BBB at the given path.

### Arguments:

* *-b path* : changes the default path, which is otherwise ~/BeagleRT. 
* *-c commands* : passes command-line arguments to the Bela program; enclose the argument string in quotes.
* *-f* : runs the project in the foreground of the current terminal, within a screen session that can be detached later (ctrl-a ctrl-d to detach from the screen session).
* *-F*: runs the project in the foreground of the current terminal, without using screen

### Usage:

````
run_project.sh [-b path] [-c "commands"] [-fF]
````


## `connect_to_project.sh`

This script brings an already running Bela program to the foreground in the terminal, so it can be run interactively (e.g.: you can display the standard output).

## `set_startup.sh`

This script enables or disables running Bela when the board starts up. Run it to make your script start automatically every time you power up the board. If the *-n* argument is passed, auto-running at startup is disabled. Otherwise, it is enabled. Like `run_project.sh`, the *-c* argument allows command line arguments to be passed to the program. The *-l* argument will run the Bela program in a loop, automatically restarting it if it quits or crashes.


## `stop_running.sh`

This script stops the Bela program running on the BeagleBone.


## `halt_board.sh`

This script halts the BeagleBone Black. Run it and wait for the on-board LEDs to stop blinking before disconnecting the board.
