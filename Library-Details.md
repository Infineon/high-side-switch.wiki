## Overview
This page should give you a short explanation about the structure of the library as well as the usage of the API. It will explain the concept behind the cross-platform approach and should help to understand the common structure of the library.

## Structure of the library
The library is set up in a way that should make it quite easy to port it to different platforms. This is why the platform abstraction layer (PAL) and the core library are written in a very abstracted way. This helps to define core features that the classes and functions have to cover. Later on the classes and functions can be defined with corresponding low level drivers of the desired platform. Here is a picture of the library structure.

<img src="images/library-structure.png" height="400ptx">

As you can see the platform abstractions layer (PAL) is the basis of the library. Like mentioned above the PAL is written highly abstracted. Therefore, the PAL consists basically only of virtual functions. It defines all necessary classes and functions that are required to represent the PROFET-Shield.

This virtual classes are then used to build a core library for the PROFET. This core library includes two classes. A class of a single high-side-switch as well as a class of the PROFET-Board, which consists of four high-side-switches. This has the advantage that the library could also be used for an single switch in a other application where only a switch is needed instead of the whole board. The structure is shown in the next picture.

<img src="images/profet-structure.png" height="300ptx">

## API
In this section the API of the PROFET is explained in detail. The API is as simplified as possible. Therefore, the library only includes a handful of functions. These functions will now be explained in detail.

The first function is the initialization function of the PROFET-Board. It is setting and enabling all the needed hardware (GPIOs, ADCs, Timer, etc.) to properly use the board. It has to be called before the PROFET can be used.
```c++
Error_t init();
```
The `Error_t` is a structure that cover all errors which can occur while using the PROFET library. Depending on the returned value of the functions the user can see what went wrong and check the section of code accordingly.

After the initialization the PROFET is operational. To enable one of the switches the function `switchHxOn(uint_8 x)` can be used. Here you can see the function.
```c++
HssBoard::Error_t HssBoard::switchHxOn(uint8_t x)
{
    switch(x)
    {
        case 1:
            hss1->enable();
            led1->enable();
            break;
        
        case 2:
            hss2->enable();
            led2->enable();
            break;
        
        case 3:
            hss3->enable();
            led3->enable();
            break;
        
        case 4:
            hss4->enable();
            led4->enable();
            break;
    }
    return OK;
}
```
As you can see the function is switching on the corresponding channel of the given value `x`. In addition it is also enabling the related LED of the channel, to indicate that the switch is on.

The function `HssBoard::Error_t HssBoard::switchHxOff(uint8_t x)` is doing the opposite. It switching of the LED as well as the switch of the chosen channel `x`.

To enable more than one switch at once you can use the function `HssBoard::Error_t HssBoard::switchesHxOn(bool h1 = NULL, bool h2 = NULL, bool h3 = NULL, bool h4 = NULL)`. This function will enable every switch that is set to `1` when the function is called. Due to the default initialization of the values with `NULL` it is not necessary to give a value for all four switches. Except you only want to enable the last switch. Here are a few example calls of the functions to see how to properly use it.
```c++
switchesHxOn(0,1,1,0); // This call will enable the switch 2 and 3. 

/** But it could have been also written like this. **/

switchesHxOn(0,1,1); // This is the same, because the last switch is by default set to 0

/** Here is another example **/

switchesHxOn(1,1); // Turn on switch 1 and 2

/** If you only want to switch on the last switch (4) you have to set the previous channels to 0, please keep that in mind **/

switchesHxOn(0,0,0,1) // This would only switch on the last switch (4)
```
This is the whole function:
```c++
HssBoard::Error_t HssBoard::switchesHxOn(bool h1 = NULL, bool h2 = NULL, bool h3 = NULL, bool h4 = NULL)
{
    if(h1 == true){
        hss1->enable();
        led1->enable();
    }

    if(h2 == true){
        hss2->enable();
        led2->enable();
    }

    if(h3 == true){
        hss3->enable();
        led3->enable();
    }

    if(h4 == true){
        hss4->enable();
        led4->enable();
    }

    return OK;
}
```
The same applies for the function `HssBoard::Error_t HssBoard::switchesHxOff(bool h1 = NULL, bool h2 = NULL, bool h3 = NULL, bool h4 = NULL)`. But instead of enabling the switches this function turns off the chosen channels.

The next function is the `float HssBoard::readIsx(uint8_t x)` of the PROFET-Shield. This function is reading the IS-Pin (current sense pin) of the chosen switch. `x` is the channel that should be read. The function is then using the `readIs()` function of the chosen switch to get the current that is flowing through it at this moment and is returning this value in *mA*.
```c++
float HssBoard::readIsx(uint8_t x)
{
    float result;
    switch (x)
    {
        case 1:
            hss1->enableDiag();
            result = hss1->readIs();
            hss1->disableDiag();
            break;
        
        case 2:
            hss2->enableDiag();
            result = hss2->readIs();
            hss2->disableDiag();
            break;
        
        case 3:
            hss3->enableDiag();
            result = hss3->readIs();
            hss3->disableDiag();
            break;

        case 4:
            hss4->enableDiag();
            result = hss4->readIs();
            hss4->disableDiag();
            break;
    }
    return result;
}
```
A similar function which is also using the IS-Pin of the switch is the diagnosis function `HssBoard::DiagStatus_t HssBoard::readDiagx(uint8_t x)`. It is using the flowing current through the switch to determine his state. That means the function is checking whether too much or too less current is flowing, a short to battery/ground is present or if a open load condition is given. This is quite helpful to be sure that the switch is working properly. The diagnosis function is taking, as well as the other functions, `x` as input value. `x` is the desired switch that should be read.
```c++
HssBoard::DiagStatus_t HssBoard::readDiagx(uint8_t x)
{
    DiagStatus_t diagStatus = NORMAL;

    float currentOn = 0.0;
    float currentOff = 0.0;

    switch(x)
    {
        case 1:
            hss1->enableDiag();
            if(hss1->getSwitchStatus() == Hss::Status_t::POWER_ON){
               diagStatus = hss1->diagRead();
            }
            else{
                oloff->enable();
                timer->delayMicro(300);
                currentOn = hss1->readIs();
    
                oloff->disable();
                timer->delayMicro(400);
                currentOff = hss1->readIs();
                diagStatus = diagnosisOff(currentOn, currentOff);
            }
            hss1->disableDiag();
            break;

        case 2:
            hss2->enableDiag();
            if(hss2->getSwitchStatus() == Hss::Status_t::POWER_ON){
                diagStatus = hss2->diagRead();
            }
            else{
                oloff->enable();
                timer->delayMicro(300);
                currentOn = hss2->readIs();

                oloff->disable();
                timer->delayMicro(400);
                currentOff = hss2->readIs();
                diagStatus = diagnosisOff(currentOn, currentOff);
            }
            hss2->disableDiag();
            break;
        
        case 3:
            hss3->enableDiag();
            if(hss3->getSwitchStatus() == Hss::Status_t::POWER_ON){
                diagStatus = hss3->diagRead();
            }
            else{
                oloff->enable();
                timer->delayMicro(300);
                currentOn = hss3->readIs();

                oloff->disable();
                timer->delayMicro(400);
                currentOff = hss3->readIs();
                diagStatus = diagnosisOff(currentOn, currentOff);
            }
            hss3->disableDiag();
            break;
        
        case 4:
            hss4->enableDiag();
            if(hss4->getSwitchStatus() == Hss::Status_t::POWER_ON){
                diagStatus = hss4->diagRead();
            }
            else{
                oloff->enable();
                timer->delayMicro(300);
                currentOn = hss4->readIs();

                oloff->disable();
                timer->delayMicro(400);
                currentOff = hss4->readIs();
                diagStatus = diagnosisOff(currentOn, currentOff);
            }
            hss4->disableDiag();
            break;
    }
    return diagStatus;
}
```
The function `HssBoard::DiagStatus_t HssBoard::diagnosisOff(float currentOn, float currentOff)` is a function that is required to determine the status of the switch and is used by the `readDiagx(uint8_t x)` function of the board. It is not meant to be used by the user directly, therefore the function will not be explained in detail.

The function ` float HssBoard::readVss()` can be used to monitor the battery voltage. It is reading the voltage directly through an voltage divider and calculates the attach board voltage accordingly. If you need further details about the calculation, take a look in the "Getting Started" of the PROFET.
```c++
float HssBoard::readVss()
{
    uint16_t adcResult = 0;
    float voltage = 0.0;
    
    adcResult = vBat->ADCRead();
    voltage = adcResult * ((float)5/(float)1024);  // Vmax/1024 LSB = Resolution of the ADC, 57/10 = Reverse Voltage devider to get the Supplyvoltage
    voltage = (voltage - vBatOffset) * vBatGain;
    voltage = voltage * ((float)57/(float)10);

    filterVbat->input(voltage);
    
    return filterVbat->output();
}
```
The last two functions of the API are used to read out the push button, if it is populated on the Shield. The first function `bool HssBoard::digitalReadButton()` is reading a logic level of the GPIO and returns, depending on state of the button, a logic `HIGH` or `LOW`. The second function `bool HssBoard::analogReadButton()` is basically doing the same but is using an analog to digital converter instead of an GPIO. 








