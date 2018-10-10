**More info coming soon.**

# CTAG FACE and BEAST Multichannel Audio Systems

Developed by Henrik Langer and Robert Manzke of [CTAG](https://hackaday.io/project/9634-ctag-face-and-beast-multichannel-audio-systems) Audio in collaboration with Bela, the [FACE](https://shop.bela.io/ctag/ctag-face) is a cape for the BeagleBone Black with 4 audio input channels and 8 audio output channels. The [BEAST](https://shop.bela.io/ctag/ctag-beast), created by stacking two FACE capes on top of each other, doubles the amount of available audio I/O to 8 input channels and 16 output channels.

The CTAG capes are fully compatible with Bela, and can take advantage of Bela’s sub-millisecond latency, along with Bela’s streamlined workflow and development tools. They can even be used together with a Bela cape to gain access to Bela’s 8 DC coupled analog inputs and outputs. They can also be used with ALSA drivers for compatibility with standard linux applications.

## Setting up

All you need to start working with Ctag is your [FACE](https://shop.bela.io/ctag/ctag-face) or [BEAST](https://shop.bela.io/ctag/ctag-beast) cape, a BeagleBone Black a USB to microUSB cable and an SD card with the latest [Bela image](https://github.com/BelaPlatform/bela-image-builder/releases) (support for Ctag has been added on [v0.3.6](https://github.com/BelaPlatform/bela-image-builder/releases/tag/v0.3.6) of the custom Bela image).

* **Getting started with Ctag and Bela**

Ctag boards are fully compatible with Bela and therefore follows the same workflow than the rest of our capes. More information on how to get set up with the Bela environment can be found on the section: [Getting started with Bela](https://github.com/BelaPlatform/Bela/wiki/Getting-started-with-Bela).

* **Getting started with Ctag and ALSA**

If you are looking into building more standard Linux applications using ALSA, we would recommend to take a look at the information provided by Henrik on this wiki page: <https://github.com/ctag-fh-kiel/bela-ctag/wiki>

## Jumper configurations

Ctag FACE and BEAST come with a set of pins that can be jumpered into different configuration to change the behaviour of the cape.

**INCOMPLETE**

### Power Supply

### Master (Face)

### Master & Slave (Beast) 
