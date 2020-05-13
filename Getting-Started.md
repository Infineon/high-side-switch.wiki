# Overview
This getting started guide should help you to properly connect the shield with the right platform and should show you how to install the required software to use the PROFET-Shield. Let's start with connecting the board.

## How to connect the PROFET-Shield
The PROFET-Shield can be used with all platforms that support the Arduino form factor. But please be aware that all these platforms have to have the same pin functionalities as the Arduino. Otherwise the whole functionality of the PROFET-Shield can not be assured.

To connect the shield you just have to assure that the notch of the Arduino Uno and the shield are above each other. Then you can just plug the shield on top of the Arduino. This is also possible with the XMC1100 Bootkit and the XMC4700 Relaxkit (see also <a href="Supported Platforms">Supported Platforms</a>). Be aware that the XMC4700 Relaxkit don't have this notch, at least not physically. But the notch is implied with white lines.

<img src="images/Uno-marked.png" height="200px" title="Arduino Uno with highlighted notch (red)" /> <img src="images/Highside-marked.png" height="200px" title="PROFET-Shield with highlighted notch (green)" />

The pin headers can also be used to figure out the right orientation. There is only one way to properly connect them.

As soon as the shield is connected to the Arduino you can connect a Micro-USB cable to the Arduino to power up the microcontroller. Make sure that no code or the example code of this repository is flashed to the microcontroller. Otherwise it can happen that the board is already activating one of the switches.

<img src="images/Uno-and-Profet.png" height="200px" title="Stacked Arduino Uno with the PROFET" />

Now you can attach the power supply to the battery pad on the board. There are two, one for a high wire gauge and the other is next to the switches pads and is meant for small cables. Don't forget to connect the ground wire!

<img src="images/Profet-Bat-and-GND.png" height="200px" title="This pictures shows the battery and ground pads" />

Now you only have to attach your desired load to the desired switch. For getting familiar with the board it is recommended to use a resistive load to check the functionality of the board and the shield.

## Install the right software
The easiest way to deploy the example code to the microcontroller is to use the Arduino IDE. The IDE can be downloaded [here](https://www.arduino.cc/en/Main/Software) (official Arduino website). A detailed installation guide can be found [here](https://github.com/Infineon/XMC-for-Arduino#installation-instructions).

To install the library of the PROFET-Shield inside the Arudino IDE there are two options. The first option is to include the library as .ZIP file. Therefore, you have to go to the [Git-Repository](https://github.com/Infineon/high-side-switch) and click on the "Clone or download" button on the right, top corner. Then chose "Download ZIP".

When the download has finished open the Arduino IDE. In the IDE open the drop-down menu of "Sketch" and chose "Include Library". Another drop-down menu opens. Here chose "Add .ZIP Library...". Navigate to the folder where the .ZIP has been downloaded to. Select the file and press "Open". Now you should be able to see the example of the PROFET-Shield as well as the library in the library section of the Arduino IDE.

![](gifs/include-zip.gif)

The second option is to include the library with the integrated library manager of the Arduino IDE. In order to do this you have to go to "Tools" and click on "Manage Libraries ...". Here you enter "high-side-switch" into the search bar and press on and wait until the library appears in the window. Now chose a desired version and install it with the "Install" button.

![](gifs/arduino-lib-manager.gif)

Now the library is added to your Arduino IDE and you can find the library inside the example folder and you're able to add the library to a sketch with the "Include Library ..." functionality of the Arduino IDE.

The Arduino IDE offers the basic needed features to program the microcontroller as well as make changes to the code, but it is not very suited to further software development. Therefore, you can also use another IDE to develop software for the board, to be precise, a plug-in for Visual Studio Code. The plug-in is called PlatformIO and to install you first have to install VS Code, which can be found [here](https://code.visualstudio.com/). Download and install VS Code.

As soon as VS Code is installed go to the "Extensions" tab on the left side of the IDE or use the short-cut (CTRL+SHIFT+X). Here search for the extension "PlatformIO". Click on "Install" next to the symbol of Platformio. Wait until the extension is installed, a restart of VS Code is maybe required. Now when you start VS Code the PlatformIO plug-in should start itself.

![](gifs/vscode.gif)

Inside of the plug-in go to the "Platforms" tab. Here you have to search for the "Infineon XMC" platform and install it.

![](gifs/platformio.gif)

Now you should be able to chose Infineon XMC boards when you create a new project with PlatformIO. The libraries can be found in the "Libraries" tab inside the PlatformIO interface. There you can install them directly. You can also include them into platformio.ini-file to use them. Details can you find [here](https://docs.platformio.org/en/latest/projectconf/). PlatfromIO offers a lot of customization options which can be found on the official [website](https://docs.platformio.org/en/latest/).
