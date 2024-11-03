Access the devices through its assigned IP Address and click the Hamburger menu in the top left of the default web page. 

<image src="https://github.com/user-attachments/assets/7493daf6-670a-40d8-b737-81ace07ee6c9" width=600px />

Select "Setup" to go to the settings web page:

## Parameters
* Boat details - Boat name and type of Radio Receiver being used (if any)
* WIF Details - Details of Infrastructure and Access Point names and access passwords
* TFT Adjustments - Delay time in seconds between image transitions on TFT screen in Slideshow mode

## Compass 

* Compass Orientation - Number of degrees to adjust the onboard compass readings to align to North more precisely if required.
* Vector adjustments - Current Deviations on each of the 3 axis in the compass. 

> Setting these to all zero will reset the calibration and the board will begin recalibrating the compass again. This can take some time and is achieved by analysing the compass readings as they are received and making any necessary adjustments.

Refer to the [Compass Calibration](compass-calibration) page for more details

## Servo Controllers

Allows addition and deletion of ADAFruit PWM Servo Controller boards. AN I2C scan is performed as part of the devices reset and can be observed in the serial debug window. Set the I2C Address to the number observed in this process.

