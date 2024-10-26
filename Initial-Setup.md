When you receive your Bot Controller it will come with firmware and web pages already installed.

## To access the web pages

* Power on the device using the USB-C port located on the board.
* Scan and join the Boat Controllers WIFI Access point once it appears in your WIFI network scan.
> * Initial WIFI Access point password as 12345678
* Using your web browser browse to 192.168.4.1
![image](https://github.com/user-attachments/assets/45a0eecd-7e2b-40cc-863e-a4baaac4f3e4)
* Use the hamburger menu in the top left corner to navigate to the setup page
>* Change the WIFI Name and WIFI password to that of your infrastructure Wifi network
>* Press the Save button to update the devices configuration
>* Press the Reset button on the device to power cycle the device and locate the device on your WIFI network.

## To attach to the devices serial debug port

* Plug the device into your computer using a USB-C Data cable. (Beware, some of these cables are power only for charging phones etc )
* If your computer does not recognise the device refer to Silabs documentation regarding [CP2102 Driver Installation](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
* Once the device has been installed and recognised, use your preferred serial communications monitoring program to observe information from the device as it is in operation. Details of the network information appear during the reset operation so the devices WIFI IP address o your WIFI network can be observed during this phase.

## Firmware Updates

Firmware updates can be applied in three ways:

* Using the Update page in the devices "Settings" web page and uploading new firmware from a bin file on your computer.
* If the device has access to the Internet from your WIFI network, it will check on Github for any firmware updates and automatically download and install them.
* Directly programming the device from your preferred ESP32 Development environment. Hold down the Enable button on the device and press the reset button to enter downloading state. The Device is compatible with the Arduino ESP32 DevKit library.


