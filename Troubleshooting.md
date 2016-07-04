At the moment, not much more than just a note of what we need to provide troubleshooting instructions for.

##Speaker does not work

* Check that your BeagleBone Black is powered with an external 5V power supply through the barrel cable.
* Check that the [[mute-speaker|Bela command line arguments]] command-line flag is set to 0 (e.g.: `-M 0`).

##File changes not reflected in the program

Solution: Clean the project

##No rule to make target

(in case old .o file is in the build/ folder)
Solution: Clean the project

##IDE does not show up
* Check IP address is correct
* Try 
```
./ide.sh start
```

##When using `build_pd_heavy.sh` you get a warning from Python of the type
`InsecurePlatformWarning: A true SSLContext object is not available.`

This would be caused by the lack of some optional python packages.
It can be fixed with
```bash
#pip install requests[security]
```
(see [here](http://stackoverflow.com/questions/29134512/insecureplatformwarning-a-true-sslcontext-object-is-not-available-this-prevent) for more info)

The command above may fail with
```
ImportError: cannot import name IncompleteRead
```
This is likely because your version of `pip` is too old (as it is the case in Ubuntu 14.04 LTS).
To fix this you will have to remove the current version of `pip` and install a more up-to-date version.
See [here](http://stackoverflow.com/questions/27341064/how-do-i-fix-importerror-cannot-import-name-incompleteread) for more info.

