
The `Makefile` that you find in the Bela repo is central to the way the board is managed.
The file is self-documenting, which means that some of the textual comments in the file are displayed to the user as you run:
```
$ make help
Usage: make [target] CL=[command line options] [PROJECT=[projectName] | EXAMPLE=[exampleName]]

PROJECT or EXAMPLE should be set for all targets except: help coreclean distclean stop nostartup idestart idestop idestartup idenostartup connect ideconnect update checkupdate updateunsafe

Targets: (default: Bela)
list: Makefile
 This Makefile is intended for use on the BeagleBone Black itself
 and not for cross-compiling
 available command line options:
 EXAMPLE=          name of the folder in examples/ to be copied to projects/ and built
 PROJECT=          name of the folder in projects/ to be built
 CL=               list of command line options to pass to the program when running
 CPPFLAGS=         list of additional flags passed to the C++ compiler
 CFLAGS=           list of additional flags passed to the C compiler
 COMPILER=         compiler to use (clang or gcc)
 LDFLAGS=          linker flags (e.g.: -L. )
 LDLIBS=           libs to link in (e.g.: -lm )
 AT=              used instead of @ to silence the output. Defaults AT=@, use AT= for a very verbose output

available targets:
help:               Show this help
Bela:               Builds the Bela program with all the optimizations
all:                Same as Bela
debug:              Same as Bela but with debug flags and no optimizations
syntax:             Only checks syntax
projectclean:       Remove the PROJECT's build objects & binary
clean:              Same as projectclean
coreclean:          Remove the core's build objects
distclean:          Restores the Bela folder to a pristine state: remove all the projects source and the built objects, including the core Bela objects.
distcleannoprompt:  Same as distclean, but does not prompt for confirmation. Use with care.
run:                Run PROJECT in the foreground
runide:             Run PROJECT for IDE (foreground, no buffering)
runscreen:          Run PROJECT in the background (detached screen)
runscreenfg:        Run PROJECT in a screen in the foreground (can detach with ctrl-a ctrl-d)
nostartup:          No Bela project runs at startup
startuploop:        Makes PROJECT run at startup and restarts it if it crashes
startup:            Makes PROJECT run at startup
stop:               Stops any Bela program that is currently running
connect:            Connects to the running Bela program (if any), can detach with ctrl-a ctrl-d.
idestart:           Starts the on-board IDE
idestop:            Stops the on-board IDE
idestartup:         Enables the IDE at startup
idenostartup:       Disables the IDE at startup
ideconnect:         Brings in the foreground the IDE that currently is running in a screen (if any), can detach with ctrl-a ctrl-d.
updateclean:        Cleans the $(UPDATES_DIR) folder
checkupdate:        Unzips the zip file in $(UPDATES_DIR) and checks that it contains a valid
updateunsafe:       Installs the update from $(UPDATES_DIR) in a more brick-friendly way
update:             Installs the update from $(UPDATES_DIR)
```
 
