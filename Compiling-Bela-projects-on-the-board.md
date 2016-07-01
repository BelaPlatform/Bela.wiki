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

A number of shell scripts are available in the `scripts/` folder that allow you to edit your project files on the host machine, copy them over to the BBB and have your project built on the BBB without the need to install any tools on your host. 

## General considerations

These are the scripts contained in the `scripts/` folder:
`build_pd_heavy.sh
build_project.sh
connect_to_project.sh
halt_board.sh
hvresources
ide.sh
run_project.sh
set_startup.sh
setup_ssh.sh
stop_running.sh
update_board`

The scripts have been tailored for use with the `bash` shell (though they are mostly compatible with `sh` as well).
There is a configuration file, `.bela_common` that contains the default values for username and IP address of the board, Bela path and to board and many other parameters and utility functions. Read about [[how to change the default values|how-to-change-default-values]] if your system is not using the most common configuration.

Extended documentation for the scripts can be accessed from the command line by invoking the script with the `--help` option, for instance 
```
$ ./stop_running.sh --help
Usage: stop_running.sh
	This script stops the Bela program which is running on the
	board regardless of how it was started.
```

As a last note, these scripts **should** be position-independent (as in: they can be run from any working directory), but if you get any error complaining about `.bela_common`, such as:
```
bash: ./.bela_common: No such file or directory
```
then try running the scripts from within the scripts/ folder itself._

## `update_board`

This script updates the core and IDE Bela files on the board, discarding all changes made on the board to the following folders and files : 
`~/Bela/core/, ~/Bela/include/, ~/Bela/Makefile, ~/Bela/libNE10.a, ~/Bela/libprussdrv.a, ~/Bela/examples/, ~/Bela/Doxyfile, ~/Bela/samples/, ~/Bela/Documentation/, ~/Bela/IDE/, /usr/lib/libpd.so`

This is the only script that does not have a `.sh` extension, because this way it can be double clicked from a GUI folder explorer on some systems (e.g.: from a finder window on Mac OSX), thus allowing terminal-impaired users to restore their board if they soft-bricked it.

When run with no parameters, it tries to install or update Bela using username `root` on IP address `192.168.7.2`.
It also asks for confirmation before running and requires to press a key before exiting.

```
All the changes to the CORE files in the remote folder ~/Bela will be LOST. The content of these files/folders will be lost:
  core include Makefile libNE10.a libprussdrv.a examples Doxyfile samples
Your projects stored in ~/Bela/projects should be safe (and surely you have already backed them up somewhere safe, haven't you?).
Are you sure you want to continue? (y/N)
```
press `y` followed by enter if you want to continue.

The default behaviour can be overridden with command line options as described below (this requires you to use a terminal).

### Arguments:
    -i arg : allows to set the username and IP address of the remote end (default: root@192.168.7.2)
    -b arg : allows to set the path to the Bela folder on the remote end. Use quotes if you use the \"~\" symbol (default: ~/Bela)
    --clean : removes all the files in the remote ~/Bela folder, INCLUDING any files you may have in the ~/Bela/projects/ subdirectory.
    -d : skips re-generating Doxygen documentation on the board.
    -n : do not update the IDE.
    --no-frills : skips some optional commands (e.g.: the IDE is not stopped/restarted).
    -y : does not prompt the user before deleting the remote files.

### Examples:
If your Bela board is configured with the default settings, e.g.: it is on IP address 192.168.7.2, you would simply run
```
$ ./update-board
```
or even just double click the file from the file browser window, if your system supports it.

If your Bela board is not on the default IP address, but it is on, e.g.: 10.0.0.10, then you would run
```bash
$ ./update_board -i root@10.0.0.10
```

If you do not want to be prompted before deleting files on the board, you would run
```bash
$ ./update_board -y
```

If you are really trying to make a quick update of the core code only (e.g.: to copy over your local changes), you would probably do
```bash
$ ./update_board -y -d -n
```
so that the script:
* does not prompt for confirmation `-y`
* does not generate the documentation `-d`
* does not update the IDE `-n`

## `build_project.sh`

This script copies a directory of source files to the BeagleBone, compiles and runs it. The Bela core files should have first been copied over using the `update_board.sh` script supplied with Bela.
The source directory should contain at least one .c, .cpp or .S file.

### Arguments:

* *-n* : the executable will not be run after compiling.
* *-b path* : will change the local path on the BeagleBone where the Bela files are found (must match the one used during  `update_board`.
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
