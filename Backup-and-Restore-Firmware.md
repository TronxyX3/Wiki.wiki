## Usbasp Pinout


![](blob:https://imgur.com/c3e7cd90-ac6b-4009-90de-568459117551)


## Backup EEPROM and FIRMWARE


`/Applications/Arduino.app/Contents/Java/hardware/tools/avr/bin/avrdude -C/Applications/Arduino.app/Contents/Java/hardware/tools/avr/etc/avrdude.conf -c usbasp -b 115200 -i 10 -p m1284p -P /dev/cu.usbserial-00000000 -U eeprom:r:TronxyX3_Autolevel_EEPROM.hex:i`

`/Applications/Arduino.app/Contents/Java/hardware/tools/avr/bin/avrdude -C/Applications/Arduino.app/Contents/Java/hardware/tools/avr/etc/avrdude.conf -c usbasp -b 115200 -i 10 -p m1284p -P /dev/cu.usbserial-00000000 -U flash:r:TronxyX3_Autolevel_FIRMWARE.hex:i`


## Restore EEPROM and FIRMWARE

