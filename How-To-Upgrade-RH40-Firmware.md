## 1. Software

Download and install Philips Flash Utility. https://github.com/SpiremtSCM/-Software-Toolbox-/raw/master/philips_flash_utility_v2.2.1.zip

## 2. Hardware
### 1. DB15 Connector 
1. Connect RH40 to computer with Terminal Box. Confirm COM port and driver installed. 
2. Short ISP and GND terminals on the Terminal Box. 
### 2. USB-C Connector
_To be added_

## 3. Upgrade
![](https://github.com/SpiremtSCM/RH40/blob/main/LPC2000%20Flash%20Utility.png?raw=true)
1. Select the corresponding COM port, and 115200 for Baud Rate in **_Communication_** section.
2. Load the firmware HEX file by clicking on **_..._** in **_Flash Programming_** section. 
3. Press and hold the power button of RH40. (keep it pressed the whole time during upgrade)
4. Click on **_Read Device ID_** in **_Device_** section.
5. Click on **_Upload to Flash_** in **_Flash Programming_** section. 

## 4. Verify

Disconnect RH40 from Terminal Box. Turn on RH40 and verify. 