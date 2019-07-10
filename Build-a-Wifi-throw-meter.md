## Compile code
Two files are needed :
* Wifi_Angle_meter_mma8452_esp01.ino
* index.h

Add ESP libraries : Open arduino software and follow instructions from [this page](http://www.electro-info.ovh/index.php?id=199) (in french)

Board options, flash size is usually 512k but can be 1M :

![](https://user-images.githubusercontent.com/10426169/60995575-0ac7f380-a353-11e9-83b3-751d4ae0cf9e.png)

## Programming
A [simple USB serial](http://www.icstation.com/esp8266-wifi-module-pinboard-cellphone-computer-wireless-communication-adapter-wifi-board-module-p-8857.html) can be used, need some soldering for a jumper and a push button.
Push the button while the USB serial is plugged to the USB port, select serial port to use if needed and finally upload.

## Schematic
A small low drop 3.3V regulator is needed here but ESP is tolerant and still working with lower voltages.

![ESP angle meter schematic](https://raw.githubusercontent.com/f5soh/aeromodeling-throw-meter/master/Images/Wifi_throw_meter_sch.png)

## Build example

Example using a case in two mirrored parts, MMA8452 in one side and ESP01 in the other side.
Parts:
* ESP-01
* ESP-01 breakout board (beware, ESP module is mounted reversed here and all markings are wrong)
* MMA8452
* voltage regulator
* Lipo battery 1S-200mAh

![](https://user-images.githubusercontent.com/10426169/60996169-68107480-a354-11e9-91f6-244d1cb08a6f.JPG)

![](https://user-images.githubusercontent.com/10426169/60996238-82e2e900-a354-11e9-8055-79240cbbd1c6.JPG)






