## Brief description
<!-- Brief information about the components features -->

The TM1637 module combines a classic 0.36″ 4-digit 7-segment display and the TM1637 LED driver, allowing you to control all digits, and the colon using only two I/O pins. The TM1637 module is ideal for displaying sensor data or temperature. It also includes a “colon” for use in clock and time-related projects.

The TM1637 handles all the work of refreshing the display after it has been updated by the microcontroller, which is a nice bonus. 

## Application
<!-- General uses for the component --> 
<!-- Though about describing the specific application of the component in the projects overall documentation? -->

The TM1637 4-digit 7-segment can be used to display different types of values, for example time, temperature, and text in the latin alphabet.

## Pin assignment and description
<!-- add diagram of the pin assignment -->

The TM1637 uses 4 pins:

### Pin description
<!-- what pins are on the component, and what do they do -->
|Pin label 	|Description						|
|-----------|-----------------------------------|
|VCC		|Primary power Supply, 5V	|
|GND		|Ground				|
|DIO		|Data Input/Output, for information of current time	|
|CLK		|Clock input, for displaying current time		|

![PinoutTM1637](https://github.com/user-attachments/assets/a165f762-3d8d-4c91-9a7a-47511dff43c1)

## Communication interface
<!-- communication protocol/interface the component uses -->

The TM1637 communicates via a two-wire bus, requiring only two data pins, VCC and ground. The TM1637 has its own proprietary data transfer protocol, but there are Arduino libraries available that hide the complexities and make communication with the display easier.
<br>

> **NOTE:** The TM1637 is not an I2C device. It uses a proprietary two-wire interface, which is similar to I2C but not compatible with it. The communication requires a clock (CLK) and data (DIO) line, but it lacks the standard I2C start/stop conditions and addressing system.

### Pin Connection
<!-- Which component pin goes to which board pin -->
On the Arduino Uno Rev 4, these pins are wired to the following pins:
|Pin label	|Arduino Board pin	|
|---------------|-------------------|
|VCC			|Power, 5V			|
|GRD			|Ground, GRD			|
|DIO | Digital Pin 2 |
|CLK |Digital Pin 3  |


![PinToArdTM1637](https://github.com/user-attachments/assets/8657db44-3bb0-4027-a711-7170e254b6ea)

> Note: Depending on the board used, the pin assignment may vary, so always refer to the documentation for that specific board.

<!-- ## Module parts -->
<!-- if it's relevant -->

## Power supply
<!-- If needed, brief information about power supply --> 
The TM1637 module gets it's power supply through the VCC. VCC is the 5V input, that is provided from the Arduino board. The TM1637 does not have an included battery power backup, therefore if the power is cut of the module will no longer work.


## Circuit/wire diagram
<!-- Add diagram -->

## Schematic diagram
<!-- Add diagram -->
![Kretsschema drawio(1)](https://github.com/user-attachments/assets/f24c78d1-5942-407b-90cb-2ee0a00aea9e)


## Software requirements/libraries
<!-- List and describe the libraries and software used/included in order to interface the component -->
<!-- Library and software documentation should be listed under resources. If the documentation is extensive, you can refer the reader to read more under Resources -->

In this project we will use the [TM1637Display library](https://github.com/avishorp/TM1637) in order to communitcate with the TM1637 module. This library is created specificlly for the TM1637 module therefore any other library like Adafruit:s is un-usable. 

The library includes methods for the created instance of the display, we will primarily use the setBrightness() and showNumberDecEx(). 

For more information about the library go to the (Github repo for the TM1637)[https://github.com/avishorp/TM1637].
## Test code
<!-- add example/test/init code from documentation -->
Test sketch to setup and read time from [RTClib library's example](https://github.com/Gr4hn/Hardware-Project/wiki/Component%3A-RTC-DS1307-module/RTClib).

```
#include <TM1637Display.h>

//Pin connection on Arduino. Could be vice versa, check your module.
const int CLK = 2;
const int DIO = 3;

TM1637Display display(CLK, DIO);

void setup() {
  Serial.begin(9600);
  
  // setBrightness(1-7)
  display.SetBrightness(7);
}

void loop() {
  display.showNumberDecEx(1234);
  delay(1000);
  display.clear();
  display.showNumberDecEx(5678);
  delay(1000);
  display.clear();
  display.showNumberDecEx(910-);
  delay(1000);
  display.clear();
}

```

## Resources
<!-- Links to datasheets -->
[Github repo](https://github.com/avishorp/TM1637/tree/master)

[Github examples](https://github.com/avishorp/TM1637/blob/master/examples/TM1637Test/TM1637Test.ino)

[Github explanation of methods](https://github.com/avishorp/TM1637/blob/master/TM1637Display.h)
<!-- Links to manuals, how-tos and guides -->
[Last minute engeringeers tutorial](https://lastminuteengineers.com/tm1637-arduino-tutorial/)