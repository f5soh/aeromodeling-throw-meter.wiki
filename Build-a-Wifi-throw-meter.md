## Compile code
Two files are needed :
* Wifi_Angle_meter_mma8452_esp01.ino
* index.h

Add ESP libraries : Open arduino software and follow instructions from [this page](http://www.electro-info.ovh/index.php?id=199) (in french)

Board options, flash size can be 512k or 1M :

If you plan to use ["Over The Air"](https://github.com/f5soh/aeromodeling-throw-meter/wiki/Firmware-updates) updates, a 1M flash size is mandatory.

![](https://user-images.githubusercontent.com/10426169/60995575-0ac7f380-a353-11e9-83b3-751d4ae0cf9e.png)

Install MMA8452 libraries from [https://github.com/akupila/Arduino-MMA8452](https://github.com/akupila/Arduino-MMA8452): 
* Download Zip archive (Arduino-MMA8452-master.zip) using the "Clone or Download" button
* Import library using Sketch menu > Include library > Add .ZIP library

![Import library](https://user-images.githubusercontent.com/10426169/61048129-490bf400-a3e1-11e9-9082-df191c75743b.png)

## Programming
A [simple USB serial](http://www.icstation.com/esp8266-wifi-module-pinboard-cellphone-computer-wireless-communication-adapter-wifi-board-module-p-8857.html) can be used, need some soldering for a jumper and a push button.
Push the button while the USB serial is plugged to the USB port, select serial port to use if needed and finally upload.

## Schematic
A small low drop 3.3V regulator will be needed here but ESP is tolerant and still working with lower voltages. (see bellow)

![ESP angle meter schematic](https://user-images.githubusercontent.com/10426169/61154364-3501e880-a4ee-11e9-9950-cca7d0811387.png)

ESP support voltage input from 2.5V up to 3.6V allowing a simpler solution in case of Lipo battery: using a diode (1V drop - 1n4148), max voltage went down from 4.2V to 3.2V.
This also allow voltage monitoring without external components, safer for Lipo battery.

![Simple schematic](https://user-images.githubusercontent.com/10426169/61754338-05d35d00-adb3-11e9-92db-06afe4c9ebd8.png)

## Build example

Example using a case in two mirrored parts, MMA8452 in one side and ESP01 in the other side.
Parts:
* ESP-01
* ESP-01 breakout board (beware, ESP module is mounted reversed here and all markings are wrong)
* MMA8452 accelerometer sensor
* Voltage regulator
* Lipo battery 1S-200mAh (WLToys v911) + connector

![](https://user-images.githubusercontent.com/10426169/60996169-68107480-a354-11e9-91f6-244d1cb08a6f.JPG)

![](https://user-images.githubusercontent.com/10426169/60996238-82e2e900-a354-11e9-8055-79240cbbd1c6.JPG)






