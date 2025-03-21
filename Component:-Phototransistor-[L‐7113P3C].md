# "Kingbright Phototransistor [L-7113P3C]"

***

## Short Description: 
The Kingbright L-7113P3C is a high-sensitivity NPN silicon phototransistor housed in a 5mm (T-1 3/4) clear lens package. It detects visible and infrared light, producing a current proportional to the light intensity. Which makes it ideal for sensing ambient light levels or detecting light sources in various applications.

![image](https://github.com/user-attachments/assets/c8954528-cb32-40e7-b29b-c28a898d114c)

Source: [kjell.com](https://www.kjell.com/globalassets/mediaassets/272927_90042.pdf)

## Example Applications: 
* Automatic brightness control for displays or lighting systems.
* Light-sensitive alarms and wake-up lights.

## Features: 
* Mechanically and spectrally matched to the infrared emitting LED lamp.
* RoHS compliant.
* Easy interfacing with Arduino and other microcontrollers.

## Pin Layout:
The component has 2 pins
* Collector (C)
    * This is where current flows into the phototransistor when it’s exposed to light.
    * It typically connects to the positive voltage (via a resistor) or directly to the analog input pin on your microcontroller.
* Emitter (E)
    * This is where current flows out of the phototransistor to ground (GND).
    * The emitter acts as the return path in the circuit.

| Pin Name      | Function                     | Typical Connection        |
|---------------|------------------------------|---------------------------|
| Collector (C) | Light-controlled current input | Analog input (A0) and/or resistor to 5V |
| Emitter (E)   | Current output to ground      | GND                      |

## Relative Spectral Sensitivity:
(how sensitive a light-sensing component is to different wavelengths of light)

![image](https://github.com/user-attachments/assets/11a2ad33-8fcd-40ae-b467-40d1233a7bd1)

Source: [kjell.com](https://www.kjell.com/globalassets/mediaassets/272927_90042.pdf)

## Resources:
Datasheet: [kjell.com](https://www.kjell.com/globalassets/mediaassets/272927_90042.pdf)