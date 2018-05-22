Salt is a Eurorack module based on Bela. To learn more about Salt's features, visit [bela.io/salt](https://bela.io/salt); to buy Salt, visit [shop.bela.io/salt](https://shop.bela.io/salt).

Salt is mostly compatible with the regular Bela environment, however there are a number of things that you may want to keep in mind.

## Factory-loaded patches

Salt comes with a number of pre-loaded patches, so the moment it arrives to you, you can just plug it in your Eurorack power supply (red strip down!), wait a few seconds and you will hear some inharmonic oscillators (`DuoWave`). Hold press the left-most button for one second or so and you will start the next patch, a wavetable-based drum machine (`LilMonsta`). Keep going and you will find a power Chorus effect (`MadChorus`), a vocal tract simulator (`PinkTrombone`!), a `TapeDelay` simulator.

## Restarting

In the scenario where both the Eurorack and the USB are connected and you tell Salt to stop (e.g.: using the Shutdown button in the IDE), in order to power it back on you will have to remove power from both the USB and the Eurorack power supply (e.g.: switch it off) and then re-apply either. If you only remove one of the two sources, and then reconnect the other one, the unit will not restart. This is because the BeagleBone that is inside it needs to be completely powered down before it can be restarted.

## Programming

Salt can be programmed just like any other Bela board. Just connect it to your computer and follow the instructions [here](Getting-started-with-Bela) to get started.

## Loading your own patches

Once you are done developing one or more patches, you may want to be able to run that (or those) patches without having to use your computer. If it is just a single patch you want to run, just select it from the "Run project on boot" menu in the ![Preferences](./Images/preferences.png) tab of the IDE. If you have multiple projects that you would like to cycle through, then you have to go through a two-step process:
- in the Project tab, rename those projects that you want to cycle through so that their name starts with `loop_`
- in the Preferences tab, from the "Run project on boot" dropdown menu, select `•loop_*•`.

Once this is done, you can restart the board and you will be able to cycle through these patches (in alphabetical order) by hold-pressing the left-most switch for 1 second.

In fact, the procedure above is the one used to pre-load the factory patches: those are the patches available in the examples tab under `13-Salt` (or [here](https://github.com/BelaPlatform/Bela/tree/dev-modular/examples/13-Salt)), copied to the `projects/` folder for your convenience (as explained [below](#advanced-build-a-salt-image). You can safely edit/remove them from the `projects` tab: they will be left untouched in the `examples`. 

## Custom faceplates

Salt comes with a white aluminium face plate pre-installed and two spare clear acrylic faceplates, to be used for your own custom designs. We will provide design files for these soon.

## Updating Salt

Support for Salt is currently provided only on the `dev-modular` branch of the Bela core code. In case you want to update your board, make sure you use the code from the `dev-modular` branch, following the instructions [here](https://github.com/BelaPlatform/Bela/wiki/Updating-Bela#getting-the-experimental-release).

### Advanced: build a Salt image

If you want to build a Salt image from scratch, or if you update your image and want to make it salty again, you will have to:
- grab an image release (v0.3.3 or above) from https://github.com/BelaPlatform/bela-image-builder/releases
- flash it on an SD card (see [here](https://github.com/BelaPlatform/Bela/wiki/Manage-your-SD-card#flashing-an-sd-card))
- boot the board with that image
- clone the Bela git project on your computer, checkout the `dev-modular` repo and update the board:
```
git clone https://github.com/BelaPlatform/Bela
cd Bela
git checkout dev-modular
./scripts/update_board -y
```
- optionally:
  - copy the Salt examples to the `projects/` folder and make them runnable in a loop at startup. Run on the board:
```
ssh root@192.168.7.2
cd Bela
./scripts/make_examples_loop.sh
```
then reboot and make sure it works. You should be able to cycle through them by hold-pressing switch 1 for one second at a time.
