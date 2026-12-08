# Beatmania JKOC Pico Mod Rough Steps
* Flash Santroller 2 to a Pi Pico
* Disassemble the controller
* Desolder the cable from the main board to the turntable encoder PCB
* Resolder it with pins 1 and 4 not connected
* Solder the button module wires from the main board to Pico GPIO 2-10
* Solder a wire from 3V3 on the pico to the purple wire on the PS2 controller connector
* Solder pin 3 from the Encoder pcb and pin 12 from the main board to the Pico's ground pins
* Solder pin 1 and 4 from the encoder PCB to Pico GPIO 18 and 19
* Find a place to mount the pico and cut/reuse a hole
* Import `S2 Config.json` from here into Santroller 2


Huge shoutout to Sanjay for a ton of help with this and making Santroller

## Pinouts
### Button board to main board pin out:
1 = Unknown (doesn't seem to connect through to the opposite connector)
2 = Button 7
3 = Button 6
4 = Button 3
5 = Button 4
6 = Button 5
7 = Button 1
8 = Start
9  = Select
10 = Button 2
11 = GND
12 = GND


### Encoder PCB:
1 = P11 C
2 = P11 A
3 = both E & K (GND)
4 = P12 C
5 = P12 A