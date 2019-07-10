# Wifi throw/Angle meter usage

## Description
The ESP module works as a AP (Access Point), you simply need to connect to the sensor using a device with Wifi network and a browser. (Tablet, phone, laptop...)
![](https://user-images.githubusercontent.com/10426169/60995035-0222ed80-a352-11e9-9545-eb693f143f46.png)

First ESP sensor powered is configured as AP and second sensor (if any) remains automatically connected to first sensor.

## Data tab
This tab show the data from sensor(s):
* Angle
* Throw
* Min / Max values recorded while measuring.

![Data tab](https://user-images.githubusercontent.com/10426169/60999236-ee2fb980-a35a-11e9-9ef0-07a5a7577547.png)

## Settings tab
Here the user can define chord dimensions and min/max limits for visual alarm in red.

![Settings tab](https://user-images.githubusercontent.com/10426169/60999315-26cf9300-a35b-11e9-9a06-bbb88081b49d.png)

## Calibrations tab
MMA8452 sensor is a cheap accelerometer sensor: while rotating from level to -90° or 90° degrees a error around 1.5° is common. Fine calibration allow to reduce error around 0.3°.

![Calibrations tab](https://user-images.githubusercontent.com/10426169/60999519-a8272580-a35b-11e9-8633-a80dd39e0cb4.png)

In this example the Y axis is pointing down and show a value around +1g with a steady sensor, same Y axis will show a value around -1g after be rotated on the other side (pointing up), if not, try adjusting the offset using the slider.
Others axis (X, Z) shows values around 0g.
For current measuring around the X axis, only the "g" data from Y axis and Z axis is used for angle computation.

_Screenshots from the 10 july 2019 version_