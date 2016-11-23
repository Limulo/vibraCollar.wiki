Welcome to the vibraCollar wiki!

## Reference Spreadsheet

* [spreadsheet](https://docs.google.com/spreadsheets/d/1UrFJ6ol7iAdWMtofXXedSeSbeaIzjXZirFW49yWJppI/edit#gid=0)

## Some ideas to start with:
Here are some ideas to start thinking about how to create what we need:
* [Adafruit Haptic Headband](https://learn.adafruit.com/haptic-headband?embeds=allow);

## Components
Here's a list of the components that we might need to build the system:

### The Collar:
#### Microcontroller
(the smaller the better)
* [Arduino Micro](https://store.arduino.cc/product/GBX00053) (18,00 eur + VAT)
* [Arduino Mini 05](https://store.arduino.cc/product/A000087) (14,00 eur + VAT)
* [Arduino Lilypad](https://store.arduino.cc/product/A000011) (15,90 eur + VAT)
* [Adafruit Flora](https://www.adafruit.com/product/659)
* Teensy
* Gemma

and a way to power it, some sort of **battery** or similar.

#### Vibration Motor
* a [vibration motor](https://www.adafruit.com/products/1201).
* (optional) a motor driver circuit thank to which we will be able to create different vibration patterns. Here's the Adafuit [DRV2605L](https://learn.adafruit.com/adafruit-drv2605-haptic-controller-breakout);

#### Remote control
We can try to use these devices:
* [RF Link receiver](https://www.sparkfun.com/products/10535)
* [RF Link transmitter](https://www.sparkfun.com/products/10532)

or 

#### Similar components
* Receivers - RX-B1 (433.92MHz) (also known as ST-RX04-ASK)
* Transmitters - TX-C1 (433.92MHz)
* Transceivers - DR3100 (433.92MHz)

##### Tutorial
This is a [great tutotial](http://www.gammon.com.au/forum/?id=11506) on how to create a remote-controlled car.

#### Battery
* [Here](https://learn.adafruit.com/all-about-batteries?view=all)'s a tutorial on batteries by **lady ada**. [Here](https://learn.adafruit.com/li-ion-and-lipoly-batteries)'2 another one on **LiPo** battery.

* **Notes**: If we find that we need a LiPo battery its necessary to also buy a LiPo battery charger like [this one](https://www.adafruit.com/products/1304). You can use it to charge your battery directly form you USB port!

### The remote controller
TODO

## Buiding Process

According to the [Adafruit reference](https://www.adafruit.com/products/1201) the vibration motor can be powered with a tension that goes from 2V to 5V. Greater the tension, greater also the vibrations produced and the current consumption.
To avoid this consumption of current (so to use the motor with an Arduino pin) and also to reduce the strength of the vibration we can try putting a 100-1000 ohm in series.

A different experiment we can make is to us a **PN2222 transistor configuration** as shown in [this](https://learn.adafruit.com/adafruit-arduino-lesson-13-dc-motors) tutorial.
