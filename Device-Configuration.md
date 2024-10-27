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

> Moving the board in an exagerated manner after resetting the compass will speed up this process. A message of "Compass Bias adjusted" will appear in the debug screen as new observations are made by the device.
 
> The device will periodically update it's config file with new calibration data as it is determined (Once every 60 seconds if adjustments are made).
If you change the devices settings without rebooting the device you risk having the changes lost as the compass re-writes a new setting file during updates.

## Servo Controllers

Allows addition and deletion of ADAFruit PWM Servo Controller boards. AN I2C scan is performed as part of the devices reset and can be observed in the serial debug window. Set the I2C Address to the number observed in this process.

