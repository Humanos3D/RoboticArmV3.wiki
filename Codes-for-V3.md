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

Following next in the code are the parameters for the signal acquisition, which are explained on the table below:

Parameter | Description | Value
---|---|---
baseline | When reading the signal, any signal value below this value will be a zero open and closed position. Change this value depending on the level of noise you are having | 1000
sampleRate | Try `SAMPLE_FREQ_500HZ` or `SAMPLE_FREQ_1000HZ` depending on which frequency it works better | SAMPLE_FREQ_500HZ
 SIGNAL_THRESHOLD |Change this parameter depending on how much strength is going to be applied to activate the arm | 3.0
interval | The interval for taking a sample rate, leave it as it is | 1000000ul / sampleRate
struct_message | A message structure to send data to the ESP32| 
humFreq | A Notch Frequency filter applied to eliminate the powerline noise, this filter is useful when calibrating the sensor, if you are working on a desk computer or your computer is charging. In places with 60Hz power line: "NOTCH_FREQ_60HZ", In places with 50Hz power line: "NOTCH_FREQ_50HZ"  | NOTCH_FREQ_60HZ
broadcastAddress[] | Here is where the MAC addres is written, for more instructions on this, click [here](https://github.com/Humanos3D/RoboticArmV3/wiki/Loading-code-V3) |  {0xCC,0x50,0xE3,0x96,0x1D,0xF4}

# ESP32
## Setting parameters

In the following section you will find:

- A full list of the parameters in the code that you may or will need to modify
- An explanation of their purposes
- Recommended values for them (or in the case that they will need to be modified, recommended initial values to start your calibration at).

The code for the ESP32 to act as a signal receiver and as an actuator for the servo motors can be found [here](https://github.com/Humanos3D/RoboticArmV3/blob/main/EMGReceiverFinal.ino).

The following list shows the libraries included and the definitions made for the code. The _LED_BUILTIN_ definition is used as a confirmation signal when a contraction is received and the servo is moving, the _ServoPin_ is the actuator pin which sends the data to the MG92B to activate, and the _Hig_s_ and _Low_s_ are flags for the state of the code to open and close the hand.
```
 // Inclusion of libraries and definitions
#include <esp_now.h>
#include <WiFi.h>
#include <Servo.h>
#define LED_BUILTIN 2
#define ServoPin 14
#define High_s 1
#define Low_s 0
Servo servo; 
```

Following next in the code are the parameters for the signal reception and movement of the hand, which are explained on the table below:

Parameter | Description | Value
---|---|---
struct_message | A message structure to recieve data from the ESP8266 |
broadcastAddress[] | Here is where the MAC addres is written, it must be the same as the one written in the previous code | {0xCC,0x50,0xE3,0x96,0x1D,0xF4}
 SIGNAL_THRESHOLD |Change this parameter depending on how much strength is going to be applied to activate the arm | 3.0
state | A State conditional, it is used as a flag for the confirmation of a recieved signal with a value above the established threshold| 0
count | A counter for the number of times thia a contraction signal is received, this is based on the number of times that the voltage threshold of the sensor is surpassed by a muscle contraction, this variable starts at zero| 0
pos | A variable that determines if the hand is open or closed | _Hig_s_ or _Low_s_ 
time_now | By using the _millis()_ function from arduino, starts counting the time on the infinite loop |  0
time_high| By using the _millis()_ function from arduino, starts counting the time when the signal is above the established threshold |  0
time_lapse| A signal window from the last peak of contraction, is calculated by a subtraction of the previous two varaibles|  0
SIGNAL_THRESHOLD | Change this parameter depending on how much strength is going to be applied to activate the arm| 3
WINDOW_LOW | Signal window lower limit | 100
WINDOW_UP| Signal window upper limit | 400
OPEN_HAND| If using another type of servo: servo.write(0) | 165
CLOSED_HAND| If using another type of servo: servo.write(180) | 20
GRIP_DELAY| A delay while the hand is moving, this variable is in miliseconds | 300
TIMEOUT| Time after wich the servos will stop trying to turn | 1000

Remember to load the codes as it is instructioned on [here](https://github.com/Humanos3D/RoboticArmV3/wiki/Loading-code-V3), and don't forget to set the MAC addresses!


