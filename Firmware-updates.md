# "Over The Air" updates
Since [commit 9c556f7](https://github.com/f5soh/aeromodeling-throw-meter/commit/9c556f7cc0776209cb337fc3bbad7e255febaae6) the ESP Angle meter is able to be updated "Over The Air", this means the ESP chip can be closed into the box and updated with a simple file upload using a browser.

Please note the OTA update process need a ESP01 with **1M flash size** (> 2x sketch size)

Open http://debat.local/update, load a firmware file, push the "Upload" button and wait the ESP reboot.

 

# Firmware download
Here you can find recent firmwares to be loaded:
* [v0.1](https://github.com/f5soh/aeromodeling-throw-meter/releases/tag/0.1) First release: [Wifi_Angle_meter_mma8452_esp01_464106.bin](https://github.com/f5soh/aeromodeling-throw-meter/releases/download/0.1/Wifi_Angle_meter_mma8452_esp01_464106.bin)
* v0.1 + html layout change : [Wifi_Angle_meter_mma8452_esp01_c09beb.bin](https://drive.google.com/open?id=1UuRByoVk5Ned-iR0zw8qFicidDFYADud)
* Previous + axis choice + more bandwidth : [Wifi_Angle_meter_mma8452_esp01_0b5afe.bin](https://drive.google.com/open?id=13hiOETovdiguAxK1nBKmekCr5BRKe_Im)
* Previous + battery monitor : [Wifi_Angle_meter_mma8452_esp01_9818b1.bin](https://drive.google.com/open?id=1cf0FVp8vlf9kppa_mhdbfEVRaa-vSkDv) (latest)
