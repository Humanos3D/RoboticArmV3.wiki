# Introduction

This document will explain the codes for the Robotic Arm V3, if you want to see how to upload these codes onto their respective boards click [here](https://github.com/Humanos3D/RoboticArmV3/wiki/Loading-code-V3).

# ESP8266
## Setting parameters

In the following section you will find:

- A full list of the parameters in the code that you may or will need to modify
- An explanation of their purposes
- Recommended values for them (or in the case that they will need to be modified, recommended initial values to start your calibration at).

Due to the restricted pin layout of the ESP8266 board, the input pin used for connecting it with the OYMotion sensor is the 2nd pin which corresponds to the _GPIO2_ pin as it is shown [here](https://github.com/Humanos3D/RoboticArmV3/wiki/Circuitry-Version-3), you can change it to the _GPIO0_ pin on the definition section of the code that it is shown below, but this is not well recommended since this pin is also used for SPI_CS2 communication protocols.

The EMG transceiver code for the ESP8266 can be found [here](https://github.com/Humanos3D/RoboticArmV3/blob/main/EMGSenderFinal.ino)

```
 // Inclusion of libraries and definitions
#include <ESP8266WiFi.h>
#include <espnow.h>
#include "EMGFilters.h"
#define SensorInputPin 2 
#define CALIBRATE 0
EMGFilters myFilter;
```

Following next are the parameters for the signal acquisition, which are explained on the table below:

Parameter | Description | Value
---|---|---
baseline | When reading the signal, any signal value below this value will be a zero open and closed position. Change this value depending on the level of noise you are having | 1000
sampleRate | Try `SAMPLE_FREQ_500HZ` or `SAMPLE_FREQ_1000HZ` depending on which frequency it works better | SAMPLE_FREQ_500HZ
 SIGNAL_THRESHOLD |Change this parameter depending on how much strength is going to be applied to activate the arm | 3.0
interval | The interval for taking a sample rate, leave it as it is | 1000000ul / sampleRate
struct_message | A message structure to send data to the ESP32| 
humFreq | A Notch Frequency filter applied to eliminate the powerline noise, this filter is useful when calibrating the sensor, if you are working on a desk computer or your computer is charging. In places with 60Hz power line: "NOTCH_FREQ_60HZ", In places with 50Hz power line: "NOTCH_FREQ_50HZ"  | NOTCH_FREQ_60HZ
broadcastAddress[] | Here is where the MAC addres is written, for more instructions on this, click [here](https://github.com/Humanos3D/RoboticArmV3/wiki/Loading-code-V3) |  {0xCC,0x50,0xE3,0x96,0x1D,0xF4}

# ESP8266
## Setting parameters

In the following section you will find:

- A full list of the parameters in the code that you may or will need to modify
- An explanation of their purposes
- Recommended values for them (or in the case that they will need to be modified, recommended initial values to start your calibration at).

The code for the ESP32 to act as a signal receiver and as an actuator for the servo motors can be found [here](https://github.com/Humanos3D/RoboticArmV3/blob/main/EMGReceiverFinal.ino).

