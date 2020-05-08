# Overview
This getting started guide should help you to properly connect the shield with the right platform and should show you how to install the required software to use the PROFET-Shield. Let's start with connecting the board.

## How to connect the PROFET-Shield
The PROFET-Shield can be used with all platforms that support the Arduino form factor. But please be aware that all these platforms have to have the same pin functionalities as the Arduino. Otherwise the whole functionality of the PROFET-Shield can not be assured.

To connect the shield you just have to assure that the notch of the Arduino Uno and the shield are above each other. Then you can just plug the shield on top of the Arduino. This is also possible with the XMC1100 Bootkit and the XMC4700 Relaxkit (see also <a href="Supported Platforms">Supported Platforms</a>). Be aware that the XMC4700 Relaxkit don't have this notch, at least not physically. But the notch is implied with white lines.

PICTURE OF THE ARUDINO UNO AS WELL AS THE SHIELD WITH HIGHLIGHTED NOTCH

The pin headers can also be used to figure out the right orientation. There is only one way to properly connect them.

As soon as the shield is connected to the Arduino you can connect a Micro-USB cable to the Arduino to power up the microcontroller. Make sure that no code or the example code of this repository is flashed to the microcontroller. Otherwise it can happen that the board is already activating one of the switches.

PICTURE OF THE ARDUINO WITH ATTACHED SHIELD

Now you can attach the power supply to the battery pad on the board. There are two, one for a high wire gauge and the other is next to the switches pads and is meant for small cables. Don't forget to connect the ground wire!

PICTURE THAT SHOWS THE GND AND BAT PAD ON THE BOARD

Now you only have to attach your desired load to the desired switch. For getting familiar with the board it is recommended to use a resistive load to check the functionality of the board the shield.

## Install the right software
The easiest way to deploy the example code to the microcontroller is to use the Arduino IDE. The IDE can be downloaded [here](https://www.arduino.cc/en/Main/Software) (official Arduino website). A detailed installation guide can be found [here](https://github.com/Infineon/XMC-for-Arduino#installation-instructions).

To install the library of the PROFET-Shield inside the Arudino IDE there are two options. The first option is to include the library as .ZIP file. Therefore, you have to go to the [Git-Repository](https://github.com/Infineon/high-side-switch) and click on the "Clone or download" button on the right, top corner. Then chose "Download ZIP".

![](gifs/include-zip.gif)