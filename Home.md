# Using the SCA100T Inclinometers with this library

![SCA100T-D02](https://github.com/CsCrazy85/SCA100TD02/blob/master/Pics/SCA100TD02.JPG)

## Hardware and connections
This library is tested with Arduino Uno (R3) and Murata SCA100T-D02 Inclinometer sensor. Some edits have been made so that this library can be used with SCA100T-D01 sensor, but I haven't got access to that type so it remains untested. If someone could verify that the code works with SCA100T-D01 type sensor, it would be very much appreciated.

## Basic Usage

Declare the sensor before the loop:

**SCA100TD02** sensorName(chip-select-pin,baudrate);

`SCA100TD02 mySensor(10,500000);`

Use it like this:

angle = sensor.getAngle(SCA_ACCEL_X | SCA_ACCEL_Y); 

`angleX = sensor.getAngle(SCA_ACCEL_X); angleY = sensor.getAngle(SCA_ACCEL_Y);`
