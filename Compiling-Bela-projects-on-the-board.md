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

## Getting started with the terminal

For the purpose of using these scripts, you do not need to be a terminal wizard. Here is a summary of the few instructions you will need. Open a terminal and go through the instructions below.
Note that in this wiki we use the convention here that commands to be typed by the user are here displayed prepended by a `$`, while the output of a program is displayed without the leading `$`.

#### Execute a program

Executing a program is as simple as typing its name and hit enter. Once your terminal is open, try typing the following
```bash
$ ls

file1
file2
file3
```
again, according to the convention mentioned above, in this snippet you will only have to type `ls` followed by enter, and the program will output a list of the files contained in the current folder. So we learned the command `ls`, which lists the files in the current directory. Again, executing a program is as simple as typing its name followed by enter

##### Get help

Often times commands accept options that allow to modify their default behaviour. Most of the time, it is possible to obtain help on a command and info on the supported options by typing `--help` after the program name. Make sure you leave a space between the program name and the  `--help` option.

```bash
$ ls --help
usage: ls [-ABCFGHLOPRSTUWabcdefghiklmnopqrstuwx1] [file ...]
```
Now, the sample response above was not very informative. The response above was from a Mac OSX machine, it may be different (e.g.: more informative) on your machine.
A way of obtaining more exhaustive help on a program is to prepend the command name with `man`.

```bash
$ man ls
```

On systems that support `man`, this will bring up a detailed help file which you can browse with the up and down arrow keys and you can quit by pressing `q`.

##### Pass options to a program

As mentioned, a program may allow (or require) additional options beside the command name. We have already seen two examples above of how to pass options to a program:
```bash
$ ls --help
```
passed the option `--help` to the program `ls` and
```bash
$ man ls
```
passed the option `ls` to the program `man`.

As a general rule, the program name is going to be the first word of the line (apart for some special cases) and anything else that is separated from it by spaces is considered to be an option passed to the program. If you want to pass multiple options, you will again have to leave a space between them.
For instance the following command
```bash
$ ls -l -h
```
will list the files in the folder with the `-l` option (which means long format) and the `-h` option (which means human-readable sizes).

#### Browsing the filesystem

You will often find that you have to move to a different folder than the one you are in before you are able to execute a particular program.
To know the folder you are currently in, use `pwd` (print working directory):
```bash
$ pwd
/Users/yourname
```

To move to a different directory, use `cd` (change directory):
```bash
$ cd Desktop
```
you will have noticed that this command did not produce any output. Nothing to be worried about. When `cd` succeeds, it produces no output.
Now try
```
$ cd Bela-master
```
if you get something like
```
bash: cd: Bela-master: No such file or directory
```
then it means that you probably did not download this [[archive|https://github.com/BelaPlatform/Bela/archive/master.zip]] and unzipped it on your desktop. Do that before proceeding and make sure the `cd Bela-master` command succeeds before continuing.

## Using the Bela scripts

Now that you know everything (you need) about the terminal and you are in the `Bela-master` folder, have a look at the content of the `scripts/` folder. To do so run
```bash
$ cd scripts 
$ ls
build_pd_heavy.sh
build_project.sh
connect_to_project.sh
halt_board.sh
hvresources
ide.sh
run_project.sh
set_startup.sh
setup_ssh.sh
stop_running.sh
update_board
```

Of the listed files, `hvresources` is a folder (and depending on your shell's settings, it may be displayed in a different color), while all the others are the Bela scripts.
The help for each of those can be reached adding the `--help` option, as you learned above, e.g.:
```bash
$ ./update_board --help
```
note that there is only one small (but crucial) difference with the examples above: the program name is now preceded by a "`./`". This tells the shell to "look for the file in the current folder", which is not needed for programs like `ls` or `pwd` which reside somewhere else on your disk drive.

Every time you use a Bela script, you need to prepend "`./`" to its name, otherwise you would get something like
```bash
$ update_board
bash: update_board: command not found
```


A number of shell scripts are available in the `scripts/` folder that allow you to edit your C++ or Pd files on the host machine, copy them over to the BBB and have your project built on the BBB without the need to install any tools on your host. This way you can, e.g.: keep using your favourite text editor and feel a bit geek on the CLI.
You have to cd into the `scripts/` folder before running the scripts below.

## `update_board.sh`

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
