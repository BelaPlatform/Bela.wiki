Salt is a Eurorack module based on Bela. To learn more about Salt's features, visit [bela.io/salt](https://bela.io/salt); to buy Salt, visit [shop.bela.io/salt](https://shop.bela.io/salt).

Salt is mostly compatible with the regular Bela environment, however a number of special cases apply:

## Updating Salt

Support for Salt is currently provided only on the `dev-modular` branch of the Bela core code. In case you want to update your board, make sure you use the code from the `dev-modular` branch, following the instructions [here](https://github.com/BelaPlatform/Bela/wiki/Updating-Bela#getting-the-experimental-release).

### Advanced: build a Salt image

If you want to build a Salt image from scratch, you will have to: from scratch, you will have to:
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
  - copy the Salt examples to the `projects/` folder and make them runnable in a loop at startup:
```
ssh root@192.168.7.2
cd Bela
./scripts/make_examples_loop.sh
```
