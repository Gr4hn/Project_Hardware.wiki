## Brief description

The DS1302 Real-time clock(RTC) module is a device used to get the time and date. The module provides seconds, minutes, hours, date of month, month, day of week, and year(including leap-year compensation), and can operate in either 12-hour or 24-hour format.  The battery provides the module with 31 bytes of static RAM to keep tracking the time, even if it loses power from the Arduino.

<p align="center"><img src="https://docs.sunfounder.com/projects/umsk/en/latest/_images/16_DS1302_module.png" alt="Image of the DS1302 RTC module" width="400" /></p>
<p align="center">Source: <a href="https://www.sunfounder.com/">SunFounder</a></p>

## Hardware overview
- Operating voltage: 2.0V - 5.5V
- Current consumption: In its low-power standby mode, less than 100nA.
- Oscillator freqency: 32.768 kHZ crystal
- Battery holder, 3V CR2032
- CLK frequency/Data transfer rate: Up to 2 MHz

## Chip pinout and description
<p align="center"><img src="https://files.easybom.com/blogimg/20220222/16455093197911.jpg" alt="pinout diagram of the DS1302 chip" /><p/>
<p align="center">Source <a href="https://www.easybom.com/">Easybom</a></p>

### Pin description
|Pin label 	|Description|
|-----------|-----------------------------------|
|VCC2		|Primary powery supply, 5V|
|GND		|Ground|
|X1, X2		|Connection to 32.768 kHz Crystal|
|VBat/VCC1	|3V Battery backup input|
|DAT/IO		|Data pin, input/push-pull output. Bi directional|
|CLK/SCLK	|Serial clock pin, synchronizes data for serial interfacing|
|REST/CE	|Reset pin, input. Should be HIGH during a read or write|


## Communication interface

The DS1302 uses a synchronous serial interface to communicate with a microprocessor(compared to other RTCs that use I2C protocol). Only three wires are required to communicate; 
- DAT(data line)
- CLK(clock line)
- REST(Reset line).

The three wires all have an internal 40kΩ pulldown resistor to ground.
The communication protocol involves sending a command byte, then followed by either reading or writing a data byte over the interface. Data can be sent or received 1 individual byte at a time, or in a burst up to 31 bytes.

> Serial communication interface vs. I2C

Serial:

- Simpler hardware och software implementation than I2C
- One-to-one communication(more straight forward than I2C)
- Sends data bit-by-bit over a single wire
- 2 to 3 wires(more wires than I2C)

### Pin Connection

The three wires of the DS1302 can be wired to any of the Arduino's digital pins. 

|DS1302 Pin label	|Arduino Board pin	|
|---------------|-------------------|
|CLK/SCLK			|	Any digital pin		|
| DAT/IO			|	Any digital pin		|
| RST/CE | Any digital pin |
| VCC | 3.3 - 5V |
| GND | GND |

> Note: Depending on the board used, the pin assignment may vary, so always refer to the documentation for that specific board.

## Power supply
The DS1302 module gets it primary power supply of 2.0V - 5.5V through the VCC, provided from the Arduino board.
The DS1302 is also powered by a 3V battery input(e.g. CR2032). This allows the RTC to keep track of time even if the Arduino loses its power source, needs to be rebooted, or needs to be reprogrammed. The DS1302 can automatically switch between its main and backup power.

## Wiring diagram
<p align="center">
<img src="https://electropeak.com/learn/wp-content/uploads/2021/02/DS1302-Real-Time-Clock-Module-wire.jpg" alt="wiring diagram of the ds1302 with an Arduino" width="600" /></p>
<p align="center">Source: <a href="electropeak.com"></a></p>

## Schematic circuit diagram
<p align="center">
<img src="https://microcontrollerslab.com/wp-content/uploads/2019/12/DS1302-typical-application.png" alt="Wiring diagram with the DS1302 interfacing" width="400" />
</p>
<p align="center">Source: <a href="https://microcontrollerslab.com">Microcontrollerslab</a></p>

## Software requirements/libraries
For this project, we'll be using the [Rtc by Makuna](https://github.com/Makuna/Rtc) library. The library provides handy classes and member functions to initializing, setting, and retrieving time data.

### Installation
The easiest way to get started with the library is through the Arduino IDE.

1. Open the Arduino IDE.
2. Go to Sketch -> Include Library -> Manage Libraries
3. Search for __Rtc by Makuna__
4. Install the latest version.
 

For a more detailed description of the library's Class strucu, refer to the Rtc library documentation listed under [Resources](#resources).

## Test code
A simple code example from the [Rtc by Makuna library]. This code initializes the DS1302, sets the time at compile time, and prints the date and time to the serial monitor.(https://github.com/Makuna/Rtc/blob/master/examples/DS1302_Simple/DS1302_Simple.ino)

```
#include <RtcDS1302.h>

ThreeWire myWire(4,5,2); // IO, SCLK, CE
RtcDS1302<ThreeWire> Rtc(myWire);

void setup () 
{
    Serial.begin(57600);

    Serial.print("compiled: ");
    Serial.print(__DATE__);
    Serial.println(__TIME__);

    Rtc.Begin();

    RtcDateTime compiled = RtcDateTime(__DATE__, __TIME__);
    printDateTime(compiled);
    Serial.println();

    if (!Rtc.IsDateTimeValid()) 
    {
        // Common Causes:
        //    1) first time you ran and the device wasn't running yet
        //    2) the battery on the device is low or even missing

        Serial.println("RTC lost confidence in the DateTime!");
        Rtc.SetDateTime(compiled);
    }

    if (Rtc.GetIsWriteProtected())
    {
        Serial.println("RTC was write protected, enabling writing now");
        Rtc.SetIsWriteProtected(false);
    }

    if (!Rtc.GetIsRunning())
    {
        Serial.println("RTC was not actively running, starting now");
        Rtc.SetIsRunning(true);
    }

    RtcDateTime now = Rtc.GetDateTime();
    if (now < compiled) 
    {
        Serial.println("RTC is older than compile time!  (Updating DateTime)");
        Rtc.SetDateTime(compiled);
    }
    else if (now > compiled) 
    {
        Serial.println("RTC is newer than compile time. (this is expected)");
    }
    else if (now == compiled) 
    {
        Serial.println("RTC is the same as compile time! (not expected but all is fine)");
    }
}

void loop () 
{
    RtcDateTime now = Rtc.GetDateTime();

    printDateTime(now);
    Serial.println();

    if (!now.IsValid())
    {
        // Common Causes:
        //    1) the battery on the device is low or even missing and the power line was disconnected
        Serial.println("RTC lost confidence in the DateTime!");
    }

    delay(10000); // ten seconds
}

#define countof(a) (sizeof(a) / sizeof(a[0]))

void printDateTime(const RtcDateTime& dt)
{
    char datestring[26];

    snprintf_P(datestring, 
            countof(datestring),
            PSTR("%02u/%02u/%04u %02u:%02u:%02u"),
            dt.Month(),
            dt.Day(),
            dt.Year(),
            dt.Hour(),
            dt.Minute(),
            dt.Second() );
    Serial.print(datestring);
}
```

## Resources
[Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ds1302.pdf)

[Sunfounder - DS1302 RTC](https://docs.sunfounder.com/projects/umsk/en/latest/01_components_basic/16-component_rtc_ds1302.html#cpn-rtc-ds1302)

[Microcontrollerslab - DS1302](https://microcontrollerslab.com/ds1302-rtc-chip-pinout-example-arduino-applications/)

[Utmel DS1302 rtc](https://www.utmel.com/components/ds1302-rtc-pinout-datasheet-circuit?id=331)

[Wolles-Elektronikkiste - DS1302 and DS1307 RTC](https://wolles-elektronikkiste.de/en/ds1302-and-ds1307-rtc-real-time-clock)

[Rtc by Makuna Wiki](https://github.com/Makuna/Rtc/wiki)
