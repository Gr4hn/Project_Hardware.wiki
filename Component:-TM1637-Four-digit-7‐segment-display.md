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

![PinoutTM1637](https://github.com/user-attachments/assets/a165f762-3d8d-4c91-9a7a-47511dff43c1)


### Pin description
<!-- what pins are on the component, and what do they do -->
|Pin label 	|Description						|
|-----------|-----------------------------------|
|VCC		|Primary power Supply, 5V	|
|GND		|Ground				|
|DIO		|Data Input/Output, for information of current time	|
|CLK		|Clock input, for displaying current time		|



## Communication interface
<!-- communication protocol/interface the component uses -->

The TM1637 communicates via a two-wire bus, requiring only two data pins, VCC and ground. The TM1637 has its own proprietary data transfer protocol, but there are Arduino libraries available that hide the complexities and make communication with the display easier.
<br>

**NOTE:**

The TM1637 is not an I2C device. It uses a proprietary two-wire interface, which is similar to I2C but not compatible with it. The communication requires a clock (CLK) and data (DIO) line, but it lacks the standard I2C start/stop conditions and addressing system.

### Pin Connection
<!-- Which component pin goes to which board pin -->
On the Arduino Uno Rev 4, these pins are wired to the following pins:
|Pin label	|Arduino Board pin	|
|---------------|-------------------|
|			|			|
|			|			|

> Note: Depending on the board used, the pin assignment may vary, so always refer to the documentation for that specific board.

<!-- ## Module parts -->

## Power supply
<!-- If needed, brief information about power supply --> 


## Circuit/wire diagram
<!-- Add diagram -->

## Schematic diagram
<!-- Add diagram -->

## Software requirements/libraries
<!-- List and describe the libraries and software used/included in order to interface the component -->
<!-- Library and software documentation should be listed under resources. If the documentation is extensive, you can refer the reader to read more under Resources -->

## Test code
<!-- add example/test/init code from documentation -->

## Resources
<!-- Links to datasheets -->

<!-- Links to manuals, how-tos and guides -->