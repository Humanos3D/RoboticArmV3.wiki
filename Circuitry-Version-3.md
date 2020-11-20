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

So for this version we'll actually have two different and separate circuits, one is used to acquire and send the user's contractions and the second is for activating the arm to open or close its hand. The schematic of the circuit for the acquisition and sending of the signal is shown, this is powered by 3.7V LiPo battery, followed by a Buck type voltage converter ensuring protection against voltage spikes and regulation at 3.3 V. Also shown is the pinout of the OYMotion sensor with the ESP8266 and an on / off switch. Details about how to upload the code to this circuit are explained [here](https://github.com/Humanos3D/RoboticArmV3/wiki/Circuitry-Version-3).

<div align="center">
<img src =  "https://github.com/Humanos3D/RoboticArmV2/blob/master/wiki_images/Sender.jpg">
</div>

It is ideal if the circuit is first tried on a breadboard, the tools and elements needed are detailed [here](https://github.com/Humanos3D/RoboticArmV3/wiki/Parts-list-V3). The following schematic is for the ESP8266 circuitry, it consists of a battery holder for two Li-Ion batteries of 3.7 V and 1800 mAh of power; in the middle we can see the voltage regulation components made up of a linear voltage regulator L7805 that provides 5V and a Buck-type converter that regulates the voltage to 3.6V, each with its respective decoupling capacitors. Following this, the ESP32 is shown, which is powered at 3.6 V and indicates the pins assigned to send the different torque positions to the pair of servomotors, which are shown at the bottom of the schematic.

<div align="center">
<img src =  "https://github.com/Humanos3D/RoboticArmV2/blob/master/wiki_images/Receiver.jpg">
</div>

### Circuit Fabrication Tips
- Visually inspect each soldered joint for compliance with schematic, size, appearance, shorts, and residual damage to components/PCB; cooled solder joints will appear dull and globular, indicating questionable continuity across the connection; long applications of heat to the PCB, integrated circuits, and other components can lead to circuit failure/shorting and potential fire hazard.
- Use a multi-meter to test connections (by measuring the resistance across contacts) after creating each new soldering joint; this will slow down your fabrication process, but likely save future worry during test/debugging; identified discontinuities can be addressed immediately rather having to reverse engineer in the case of future malfunction.