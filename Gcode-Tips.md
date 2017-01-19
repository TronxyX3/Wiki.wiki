## Prime Nozzle

Tronxy X3 (no autolevel) - Tips from Eric Flies: i good tip... to start your print to prime the nozzle works like a charm. just put it at the end of your start script ... enjoy

```
G1 X0 Y20 Z0.2 F3000 ; Ready position to prime
G92 E0 ; Reset Extruder
G1 X100 E20 F600 ; Prime Nozzle
G92 E0 ; Reset Extruder
```

Tronxy X3A (autolevel) - Tips from Kay Albrecht I use a similar one but as I have Autolevel I do it on the right side 

```
G28;
G29;
G1 X210 Y210 Z0.2 F4000
G92 E0 
G1 Y10 E20 F600 ; Prime Nozzle
G92 E0 ; Reset Extruder
```