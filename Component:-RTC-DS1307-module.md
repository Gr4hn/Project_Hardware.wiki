## Brief description
The DS1307 Real-time clock(RTC) module is a device used to get the time and date. The module provides seconds, minutes, hours, date of month, month, day of week, and year(including leap-year compensation), and can operate in either 12-hour or 24-hour format. The DS1307 module also has the capability to program and emit square wave frequencies. 

## Application
RTCs are used in projects that require timing, time tracking, and task scheduling. Some examples are; data loggers, watches, clocks, servers, GPS, and automation. 
> Note: The examples are some general uses for RTC chips and/or modules, and not specific to the DS1307 or specific to this project.

## Hardware overview
The DS1307 module consists of 5 key components:
- __DS1307 RTC chip/IC:__
- __32.768 kHz Crystal Oscillator:__
- __24C32N EEPROM chip___
- __Battery holder, 3V CR2032:__



## Chip pinout and description
<!-- add diagram of the pinout of the DS1307 chip -->
<p align="center">
<img title="DS1307 pinout" alt="the pinout of the DS1307 chip" src="https://www.learningaboutelectronics.com/images/DS1307-real-time-clock-RTC-pinout.png" />
</p>


### Pin description
|Pin label 	|Description|
|-----------|-----------------------------------|
|VCC		|Primary powery supply, 5V|
|GND		|Ground|
|X1, X2		|Connection to 32.768 kHz Crystal|
|VBat		|3V Battery backup input|
|SDA		|Serial data, data input and output|
|SCL		|Serial clock, synchronizes data|
|SQW/OUT	|Square wave/Output driver|

## Communication interface
The RTC module uses I2C communication protocol, using a 2 wire serial bus interface to communicate with the microcontrolller. The I2C communication uses two pins to: Serial Data(SDA) and Serial Clock(SCL). These are connected to the corresponding I2C compatible pins on the board to synchronize, transfer, and receive data on the serial interface.

### Pin Connection
On the Arduino Uno Rev 4, these pins are wired to the following pins:
|RTC Pin label	|Arduino Board pin	|
|---------------|-------------------|
|SCL			|SCL, A5			|
|SDA			|SDA, A4			|

> Note: Depending on the board used, the pin assignment may vary, so always refer to the documentation for that specific board.

## Power supply
The DS1307 module gets it primary power supply through the VCC. VCC is the 5V input, that is provided from the Arduino board.
The DS1307 is also powered by a 3V battery input. This allows the RTC to keep track of time even if the Arduino loses its power source, needs to be rebooted, or needs to be reprogrammed. It can also provides the RTC with the capability for 56 bytes of nonvolotile RAM data storage. Through a built-in circuit that sense power failures or voltage drops, the RTC can automatically switch to its 500 nA battery backup mode.
> Note: The DS1307 module needs to have 5 volts applied(within normal limits, so between 3.3V - 5.5V) in order to be accessible to read and write data to/from it. If the battery backup mode is enabled, read and writes are inhibited. 

<!-- ## Module parts -->
<!-- if it's relevant -->

## Circuit/wire diagram
<!-- Add diagram -->

## Schematic diagram
<p align="center">
<img title="schematic of DS1307" alt="schematic of DS1307 at adafruit" src="https://components101.com/sites/default/files/inline-images/Application-Circuit.png" />
</p>

## Software requirements/libraries
For this project, we'll be using the [RTClib](https://github.com/adafruit/RTClib) library to communicate with the DS1307 module. The library provides handy classes and member functions to initialize, test connection, and set time. 

For a more detailed description of the library's Class structure and class members, refer to the RTClib library documentation listed under [Resources](#resources).
<!-- other software requirements? -->

## Test code
<!-- add example/test/init code from documentation -->
Test sketch to setup and read time from [RTClib library's example](RTClib).

```
#include "RTClib.h"

RTC_DS1307 rtc;

void setup() {
  Serial.begin(57600);
  if(!rtc.begin()) {
    Serial.println("Couldn't find RTC");
    Serial.flush();
  }
  if(!rtc.isrunning()) {
    Serial.println(""RTC is not running, set time");
    rtc.adjust(DateTime(F(__DATE), F(__TIME__)));
  }
}

void loop() {
  DateTime now = rtc.now();
  Serial.print(now.year(), DEC);
  Serial.print('/');
  Serial.print(now.month(), DEC);
  Serial.print('/');
  Serial.print(now.day(), DEC);
  Serial.print(' ');
  Serial.print(now.hour(), DEC);
  Serial.print(':');
  Serial.print(now.minute(), DEC);
  Serial.print(':');
  Serial.print(now.second(), DEC);
  Serial.println();
}
```

## Resources
[Datasheet](https://cdn.sparkfun.com/assets/5/3/1/1/3/DS1307.pdf)

[Adafruit guide - DS1307 RTC](https://learn.adafruit.com/ds1307-real-time-clock-breakout-board-kit/overview)

[Adafruit RTClib library documentation](https://adafruit.github.io/RTClib/html/index.html)

[Adafruit RTClib library RTC DS 1307 Class reference](https://adafruit.github.io/RTClib/html/class_r_t_c___d_s1307.html)