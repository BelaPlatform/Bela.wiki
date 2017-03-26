You can power Bela from an external 5V power supply either with a micro USB cable or a barrel cable (5.5mm x 2.1mm), with the negative voltage outside and the positive voltage inside ("tip positive"). 

Note, however that the internal power amplifier which drives the speaker outputs is powered only when the barrel cable is in use.

On the Bela cape, connector J1 (not populated by default) can be used as an alternate means of supplying power to the speaker amplifiers. Pin 1 of J1 is connected to the same pins on the BeagleBone Black as the barrel connector (P9, pins 5 and 6). 

J1 provides a way to power the speaker amplifiers on the BeagleBone Green, which does not have a barrel connector. Alternatively, by desoldering ferrite bead FB4 from the Bela cape (located right next to J1), the speaker amplifiers can be powered from a separate supply to the rest of the BeagleBone.

**Important:** only 5V power supplies of the correct polarity should be used with the barrel connector or J1. Connecting more than 5V to the barrel connector, or connecting the supply backwards, may destroy the BeagleBone Black and the Bela cape.
