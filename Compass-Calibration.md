The controller has an built-in LSM303AGRTR compass/accelerometer module located on the bottom side of the board.

![image](https://github.com/user-attachments/assets/e0454a67-456d-4966-aacd-7f3e28a3fcb1)

This module is quite sensitive and requires different calibration settings for most locations on the planet.

An uncalibrated compass will have difficulty determining direction and be subject to strange movement

Use the web interface setup screen to reset the compass. 

Expand the Hamburger menu on the top left corner of the web home page:

![image](https://github.com/user-attachments/assets/6ab1bca4-32d2-4681-93f5-73f0980567d6)

Choose setup from the expanded sidebar

![image](https://github.com/user-attachments/assets/a5aa33d9-d952-4121-83ec-a5aabb2eb62a)

Select Compass from the setup page tab row

![image](https://github.com/user-attachments/assets/a033a0a0-0133-40ca-8d97-249be26f7519)

Press Reset Compass then save changes to reset the compass.

![image](https://github.com/user-attachments/assets/de068ea6-57cf-489c-9a91-dc575293da7c)

[Reboot the device](Reboot-Controller) to force the changes into effect.

The control board will then begin adjusting the settings as new readings are taken. The IO12 LED on the control board flashes each time a reading is being processed.

If you have the control board plugged into your computers serial debug you will observe setting updates taking place in the output as they occur:

![image](https://github.com/user-attachments/assets/a4974800-bf62-4699-b788-305ed38456c3)

> The calibration process can be accelerated by moving the control board in an exaggerated manner. Rotate the board on all axis to allow the module to observe as many readings as possible.
 
> The device will periodically update it's config file with new calibration data as it is determined (Once every 60 seconds if adjustments are made).
If you change the devices settings without rebooting the device you risk having the changes lost as the compass re-writes a new setting file during updates.

The compass absolute position can be observed on the Controllers home web page:

![image](https://github.com/user-attachments/assets/c5c85234-23f9-4a1b-9e43-e45536633652)

If the compass is not showing North when the compass is actually facing north (Usually due to how the board is mounted within the boat), adjust the reading offset value with a positive or negative value to correct the alignment. Press Save Changes and [reboot the controller](Reboot-Controller) to force the changes into effect. after alteration for the new value to take effect.

Once calibrated the compass should be effective for locations within 50km of the location it was performed in. If moving outside this zone and greater accuracy is required perform the compass calibration again.





