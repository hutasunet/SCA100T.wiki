# Using the SCA100T Inclinometers with this library

![SCA100T-D02](https://github.com/CsCrazy85/SCA100TD02/blob/master/Pics/SCA100TD02.JPG)

## Hardware and connections
This library is tested with Arduino Uno (R3) and Murata SCA100T-D02 Inclinometer sensor. Some edits have been made so that this library can be used with SCA100T-D01 sensor, but I haven't got access to that type so it remains untested. If someone could verify that the code works with SCA100T-D01 type sensor, it would be very much appreciated.

If you have the same board what in the picture, connect the chip-select pin to CSB2. CSB1 seems to be unconnected.

**Arduino connections**
You can see the basic SPI-setup in this page: [Arduino - SPI](https://www.arduino.cc/en/Reference/SPI). So use that as a reference for the connections. 

CHIP SELECT pin can be anything you like. Your choice of pin is told to the library when you summon the constructor.

## Basic Usage

**For code examples, go to [examples-folder](https://github.com/CsCrazy85/SCA100T/tree/master/examples)**

Declare the sensor before the loop:

**SCA100TD02** sensorName(chip-select-pin,baudrate,sensorType);

Where
* chip-select-pin = any IO-pin you want
* baudrate = desired speed for the SPI bus (maximum is 500000 (500 kHz) for this type of sensors)
* sensorType = SCA100TD02 or SCA100TD01 depending what you are using


Example:
`SCA100TD02 mySensor(10,500000,SCA100TD02);`

Use it like:

angle = sensor.getAngle(SCA_ACCEL_X | SCA_ACCEL_Y); 

Example:
`angleX = sensor.getAngle(SCA_ACCEL_X); angleY = sensor.getAngle(SCA_ACCEL_Y);`

## Notes about underlying math and the sensor itself

Since I'm not a mathematician, I don't exactly know why asin()-function behaves so weird in Arduino environment. Therefore if you turn the sensor to a 90 degree angle, there will propably be errors in the value. I have tested this code to work with extreme angles to about 85 degrees or so, but above that there will be errors... On the other hand, this type of sensor is not designed to measure extreme angles, SCA100T-sensors are designed to be more of a leveling type sensors.
