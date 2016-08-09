Unless you are writing to disk, it is very unlikely that unplugging the BBB will cause any troubles. Still, it is not recommended.

There are multiple ways of turning off Bela:
- if you are using the IDE, go to the [settings](https://github.com/BelaPlatform/Bela/wiki/Bela-IDE#project-settings) tab and at the bottom you will see the shutdown board button
- if you are using the scripts, a [dedicated script](https://github.com/BelaPlatform/Bela/wiki/Interact-with-Bela-using-the-Bela-scripts#halt_boardsh) is available.
- if you are already ssh'd into the board, just type 
```$ halt```
at the CLI
- the button on the Bela cape should safely turn off the board if you hold press it for a couple of seconds. This is the recommended method when operating the board in stand-alone mode.