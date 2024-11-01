
![image](https://github.com/user-attachments/assets/ed1cace0-6a4c-4a43-903f-9c132b0f47bd)


## RC Inputs - 4/5 Ports (RC-0 to RC-3/RC-4)
Connecters for attaching RC type servos to control board. 

Please note wiring pinout (Black=Gnd, Red=5v,Yellow-Signal

![image](https://github.com/user-attachments/assets/50424971-d28b-448b-a660-2972e4290dad)

If using PPM/PWM type receivers:
> * Version 2.3 or earlier boards, ports RC-0(SBus) to RC-3 (4 Channels) can be used as inputs
> * Version 2.5 RC-0 to RC-4 ports (5 Channels) can be used as inputs

The SBus port can be used if using the receiver in either SBus or IBus configuration. 

## Servo Outputs - 16 Ports (CH-0 to CH-15)
Connector Headers for RC compatible Servos (Including Speed controllers and switches)

Please note wiring pinout (Black=Gnd, Red=5v,Yellow-Signal)

![image](https://github.com/user-attachments/assets/1ce00920-a1a5-4089-a918-776e5cf8c6d9)

A suitable BEC (Battery Eliminator Circuit) must be connected to one of the Servo or RC ports to supply power for the servos. This will also supply power to the control board. The power rating of the BEC is determined by the number and type of servos that you want to connect to the control board.

If the required power is greater than 5 amps consider using optional [ADAFruit Servo Expander modules](https://www.adafruit.com/product/815) to move some servos as each expander module can be powered by its own BEC.

## WIFI Antenna
This is a standard IPEX WIFI antenna connector at 2.4ghz. The suggested antenna (1.8dB) is supplied with the unit but may be replaced with an alternate one if found not suitable. Espessif Systems recommend gain of no more than 2.4dB on their ESP32 Wroom modules.

## TFT Interface
Connector header for optional TFT unit

![image](https://github.com/user-attachments/assets/d2ca7bdd-f415-4e5f-af7b-b00e5c6da6a6)

Pinout:

* DN - USB Data - $\color{red}{\textsf{V2.5 Boards and Later}}$
* DP - USB Data - $\color{red}{\textsf{V2.5 Boards and Later}}$
* 5V - 5 Volt DC Power Supply (Source/Supply)
* 3V3 - 3.3 Volt DC Power Supply (Source only)
* GND 
* Reset - TFT Unit Reset
* DC - DC Pin
* MISO - Master In Slave Out
* MOSI - Master Out Slave In
* SCK - Data Clock
* TFT-CS - Chip Select TFT
* TS-CS - Chip Select Touchscreen
* SD-CS - Chip Select SD Card

## USB Connector
Type C USB port for power supply to control board only and serial debug interface

## I2C Interface
I2C Connector header for communications to other I2C compatible boards.

![image](https://github.com/user-attachments/assets/c475997c-4dfa-4dec-beef-cb377cd21cb3)

* 3.3v - 3.3 volt supply pin
* SDA - Serial Data Pin
* SCL - Serial Clock Pin
* OE - OE Enable Pin
* GND - Ground Pin

Version 2.5 and Later boards have a duplicated row of pins to allow parallel attachment of 2 servo controllers (fore and aft) rather than serially chaining through the adapters.

## GPS Interface

![image](https://github.com/user-attachments/assets/56e53994-1fc5-44eb-83bb-b7451aa2879f)

* Tx- Data Transmit Pin
* Rx - Data Receive Pin
* GND - Ground Pin
* 5v - 5 volt supply pin

A serial data interface to allow connection of optional GPS Modules

I found GPS data updates to be too slow for use in gun control, but it may become useful at a later stage for instances when connection is lost to the boat while in the water. It should be possible to get the boat to return to launch point at reduced speed.

## Rear of board Resistor R-38

![image](https://github.com/user-attachments/assets/93fa7167-ae53-4cb0-a38b-ef5940cc16cb)

V2.5 boards or later

De-solder this resistor to decouple the onboard compass.

This allows an optional [Adafruit LSM303AGR compass](https://www.adafruit.com/product/4413) to be remotely attached through the I2C interface if required.

If at a later stage you require the onboard compass to be reactivated, simply apply a drop of solder to the exposed solder pads.





 




