## Usbasp Pinout

![](https://i.imgur.com/0nDYtEv.jpg)

## Arduino Uno as ISP Pinout

```
 * pin 1 MISO (Melzi) on pin 12 (Arduino)
 * pin 3 SCk  (Melzi) on pin 13 (Arduino)
 * pin 5 Reset(Melzi) on pin 10 (Arduino)
 * pin 4 MOSI (Melzo) on pin 11 (Arduino)
```

```
Arduino – USBasp
5V ---- 2
GND ——– 10
13 ———— 7 (SCK)
12 ———- 9 (MISO)
11 ———- 1 (MOSI)
10 ——— 5 (RESET)
```

## 

## Backup EEPROM and FIRMWARE \(warning: this is not working\)

### backup eeprom

`/Applications/Arduino.app/Contents/Java/hardware/tools/avr/bin/avrdude -C/Applications/Arduino.app/Contents/Java/hardware/tools/avr/etc/avrdude.conf -c usbasp -b 115200 -i 10 -p m1284p -P /dev/cu.usbserial-00000000 -U eeprom:r:TronxyX3_Autolevel_EEPROM.hex:i`

### backup firmware

`/Applications/Arduino.app/Contents/Java/hardware/tools/avr/bin/avrdude -C/Applications/Arduino.app/Contents/Java/hardware/tools/avr/etc/avrdude.conf -c usbasp -b 115200 -i 10 -p m1284p -P /dev/cu.usbserial-00000000 -U flash:r:TronxyX3_Autolevel_FIRMWARE.hex:i`

## Restore EEPROM and FIRMWARE

### restore firmware

`/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/bin/avrdude -C/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/etc/avrdude.conf -v -patmega1284p -cusbasp -Pusb -Uflash:w:TronxyX3_Autolevel_FIRMWARE.hex:i`

## Backup / Restore with Arduino UNO

Program uno with "Arduino as ISP" sketch from examples

### Backup

`/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/bin/avrdude -C/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/etc/avrdude.conf -v -patmega1284p -cstk500v1 -P/dev/cu.usbmodem1411 -b19200 -U flash:r:TronxyX3_TESTE.hex:i`

### Restore

`/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/bin/avrdude -C/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/etc/avrdude.conf -v -patmega1284p -cstk500v1 -P/dev/cu.usbmodem1411 -b19200 -Uflash:w:TronxyX3_TESTE.hex:i`

`/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/bin/avrdude -C/Users/xcorex/Library/Arduino15/packages/arduino/tools/avrdude/6.0.1-arduino5/etc/avrdude.conf -v -patmega1284p -cstk500v1 -P/dev/cu.usbmodem1411 -b19200 -Uflash:w:/var/folders/x6/17svhgds0x7889jbwj0rb4y80000gp/T/build9bfbb337bcfd6031d580e1c6121c2207.tmp/Marlin.ino.hex:i`

