## Usbasp Pinout


![](https://i.imgur.com/0nDYtEv.jpg)


## Backup EEPROM and FIRMWARE

### backup eeprom

`/Applications/Arduino.app/Contents/Java/hardware/tools/avr/bin/avrdude -C/Applications/Arduino.app/Contents/Java/hardware/tools/avr/etc/avrdude.conf -c usbasp -b 115200 -i 10 -p m1284p -P /dev/cu.usbserial-00000000 -U eeprom:r:TronxyX3_Autolevel_EEPROM.hex:i`

### backup firmware

`/Applications/Arduino.app/Contents/Java/hardware/tools/avr/bin/avrdude -C/Applications/Arduino.app/Contents/Java/hardware/tools/avr/etc/avrdude.conf -c usbasp -b 115200 -i 10 -p m1284p -P /dev/cu.usbserial-00000000 -U flash:r:TronxyX3_Autolevel_FIRMWARE.hex:i`


## Restore EEPROM and FIRMWARE

### restore firmware

`/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/bin/avrdude -C/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/etc/avrdude.conf -v -patmega1284p -cusbasp -Pusb -Uflash:w:TronxyX3_Autolevel_FIRMWARE.hex:i `


## Backup / Restore with Arduino UNO

Program uno with "Arduino as ISP" sketch from examples

`/Applications/Arduino.app/Contents/Java/hardware/tools/avr/bin/avrdude -C/Applications/Arduino.app/Contents/Java/hardware/tools/avr/etc/avrdude.conf -c avrisp -P /dev/cu.usbmodem1411  -b 19200 -p m1284p -Uflash:w:TronxyX3_Autolevel_FIRMWARE.hex:i`