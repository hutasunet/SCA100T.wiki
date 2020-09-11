# Using the SCA100TD02 Inclinometer with this library

![SCA100T-D02](https://github.com/CsCrazy85/SCA100TD02/blob/master/Pics/SCA100TD02.JPG)

## Hardware and connections
This library is tested with Arduino Uno (R3) and Murata SCA100T-D02 Inclinometer sensor. 

## Basic Usage

Declare the sensor before the loop:

**SCA100TD02 ** sensorName(chip-select-pin,baudrate);

`SCA100TD02 mySensor(10,500000);`

Use it like this:

angle = sensor.getAngle(SCA_ACCEL_X | SCA_ACCEL_Y); 

`angleX = sensor.getAngle(SCA_ACCEL_X); angleY = sensor.getAngle(SCA_ACCEL_Y);`
