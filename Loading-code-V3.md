# Introduction

This document will cover setting of all parameters and programming of the ESP8266 and ESP32. Some coding experience is required.

## Programming the ESP8266

Due to its size of 24.8mm x 14.3mm and that this device does not have an USB port to directly connect it to a computer, some breadboarding is needed in order to achieve this. In the following image is the ESP8266 pin layout and a breadboard layout for connecting the ESP8266 to an Arduino UNO which will link the device to your computer. If you need a more detailed explanation, in this [guide](https://programarfacil.com/podcast/como-configurar-esp01-wifi-esp8266/) created by Luis del Valle Hernández you will find the complete tutorial on how to do it

<div align="center">
<img src="https://github.com/Humanos3D/RoboticArmV2/blob/master/wiki_images/ESP8266_01X.jpg" > 
</div>

The P1 button held down while the code is uploading to the esp8266, the P2 button is used for resetting the device, the resistors for R1, R2, R3 and R4 are used for adjusting the voltages that the SoC needs to operate, remember to set the input voltage to 3.3V, if it is fed with 5V it might be damaged, in the picture below a MB102 power supply is used for this purpose.

<div align="center">
<img src="https://github.com/Humanos3D/RoboticArmV2/blob/master/wiki_images/PROGRAMAR-ESP01-ARDUINO-04.png"> 
</div>

Now that your ESP8266 is connected to a computer, the next step is to install the ESP8266 Module by adding the corresponding _.json_ file in the Arduino IDE. To do this the following steps are taken directly from [Luis del Valle's guide](https://programarfacil.com/podcast/como-configurar-esp01-wifi-esp8266/), you can visit his website for an even more detailed explanation.

- 1. Add URL for additional boards: Open the preferences found in _File> Preferences_, then where it says Manager of Additional Card URLs, copy the following link: _http://arduino.esp8266.com/stable/package_esp8266com_index.json_. And click the Ok button.

<div align="center">
<img src="https://programarfacil.com/wp-content/uploads/2017/01/ide-arduino-preferencias.png"> 
<img src="https://programarfacil.com/wp-content/uploads/2017/01/ide-arduino-gestor-urls-tarjetas.png"> 
</div>

- 2. Add the ESP8266 drivers: Go to _Tools> Board: «Arduino UNO»> Board Manager ..._, then in the board manager search for _ESP_ and install the ESP8266 by ESP8266 Community. And with these steps, we have the Arduino IDE configured to program our board. NOTE: Remember that if you are going to use an Arduino or any other SoC you have to change it back again to the previous configuration. Also this installation only needs to be done once on your IDE.


<div align="center">
<img src="https://programarfacil.com/wp-content/uploads/2017/01/ide-arduino-gestor-tarjetas.jpg"> 
<img src="https://programarfacil.com/wp-content/uploads/2017/01/ide-arduino-gestor-tarjetas-buscar.jpg"> 
</div>

### Checking the MAC Adress
So that there is only communication between our two devices, the ESP8266 and the ESP32, without interference with other devices, the communication protocol used is ESP-NOW, making use of the wi-fi communication that both devices have.

## Programming the ESP32