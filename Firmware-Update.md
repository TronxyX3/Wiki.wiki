## Firmware update steps

1. Move the jumper on your melzi board to USB power
2. Unplug mini sd card
3. Install Arduino IDE Latest version [http://arduino.cc](http://arduino.cc)
4. open Arduino IDE, go to file -> preferences and add this url to board manager url `https://raw.githubusercontent.com/Lauszus/Sanguino/master/package_lauszus_sanguino_index.json`
5. Go to board manager find **Sanguino** and click **Install board**
6. Go to Tools -> board -> and Select **Sanguino** board, then select **Atmega1284p/16 Mhz**
7. Download Firmware for your Tronxy X3 printer depend of what type you have from the list below
8. Look for .ino file, open it with arduino
9. Click upload button
10. Unplug usb
11. move back jumper from USB power
12. Plug mini sd card

## Unofficial Firmware for Tronxy Marlin

* Marlin RC8 for Tronxy X3 Autolevel - https://github.com/TronxyX3/Marlin/tree/Tronxy_X3_Marlin_RC8 
* Marlin RCBugFix for Tronxy X3 Autolevel - https://github.com/TronxyX3/Marlin/tree/Tronxy_X3_Marlin_RCBugFix
* Marlin 1.0.2-2 (latest stable marlin) for Tronxy X3 Autolevel - https://github.com/TronxyX3/Marlin/tree/Tronxy_X3_Marlin_1.0.x

## Official Firmware for TronxyX3

* X3A - Marlin 1.0.0 (old default version) from Tronxy - https://github.com/TronxyX3/TronxyX3_MarlinV1_Autolevel
* X3 - Repetier (old default version) - https://github.com/TronxyX3/tronxy-x3-repetier-firmware