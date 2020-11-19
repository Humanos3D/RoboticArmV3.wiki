# Introduction 
This document will cover the preparation of all of the electronic components of the arm. It will include a general schematic of the electronic components of the arm as well as a detailed suggested layout for the main circuit board.

Basic electronics skills are assumed such as:

- Soldering/Desoldering components
- Connection testing using a multimeter
- Incorporating insulation solutions such as heat shrink, glues and foam
- If you do not feel confident there are a lot of guides online for good soldering practices and basic hobbyist electronics. You can always practice by soldering (and desoldering) header pins to a PCB and soldering wires together.

# Electronic Schematics

For this version of the Robotic Arm, the main SoC was changed from Arduino to the ESP32-WROOM-32.This device is a microcontroller with a Wifi and Bluetooth module with a frequency range of 2.4 GHz ~ 2.5 GHz, which allows a variety of applications with a current consumption in sleep mode less than 5 uA, making it suitable for portable and battery powered electronics applications. The ESP32 is in charge of receiving a wireless command from the user to activate a pair of servomotors attached to the mechanical structure of the prosthesis.

Another main change from the previous version is the addition of ESP8266, this one is responsible for wirelessly processing and sending the signal acquired by the OYMotion sensor from the user's muscle contractions. The ESP8266 also has the mentioned modules at a frequency of 2.4 GHz, which can work in standalone applications or as a slave to a guest microcontroller, it also has protocols and capabilities such as an analog-digital converter, PWM modulation, SPI communication, I2C, among others.

<div align="center">
<img src =  "https://github.com/Humanos3D/RoboticArmV2/blob/master/wiki_images/esp32.jpg">
<img src =  "https://github.com/Humanos3D/RoboticArmV2/blob/master/wiki_images/esp8266.png">
</div>

So for this version we'll actually have two different and separate circuits, one is used to acquire and send the user's contractions and the second is for activating the arm to open or close its hand. The first schematic below is for the ESP32 circuitry, details about how to upload the code are explained [here]()

<div align="center">
<img src =  "https://github.com/Humanos3D/RoboticArmV2/blob/master/wiki_images/Sender.jpg">
</div>