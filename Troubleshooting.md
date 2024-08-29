> This page summarizes some of the issues encountered related to the electrical, mechanical, or firmware components of the project

## Resistor roll skewing/jamming

### Problem

### Root Cause(s)
* Shaft collars are not aligned properly and cause roll to not move in a straight line
* Shaft collars are not attached to the rod properly and do not rotate with the rest of the mechanism
* Bent resistors get caught on edge of output lid

### Solution(s)
* Align shaft collar properly, make sure its properly secured to the rod and rotates with it
* Added sloping thing to output lid so it doesnt get stuck

## Blades not cutting tape

### Problem
One side (or both sides) of tape is not cut properly. Blades get stuck and servo motors stall.

### Root Cause(s)
* **Lack of support on sides of tape**
* Uneven rotating of servo motors
* More torque required than servo can handle

### Solution(s)
* Change wall to have servo motors lower down
* Change wall to have supports holding edge of resistor tape

## Not registering keys on keypad

### Problem
During development of UI, keys were not being registered despite best efforts to map them properly in the code and check connections using DMM.

### Root Cause(s)
* Cheap ass manufacturing 💀 solder pads detached from the PCB
* Weird mapping (different from other previously tested keypad from the club room)

### Solution(s)
* Open up keypad, rip out trash solder pads and solder wires directly to the traces
* Find some guy on youtube with the same keypad and steal his key mapping 😄 

## Controller MCU constantly browning out
After attaching the controller MCU to the assembly, there is weird behaviour with the arduino mega constantly resetting; onboard LED is in unstable flashing state.

### Ideas/possible solutions
* Check with oscilloscope to see if brownout is actually happening
* Replace arduino 
* Power arduino mega via different power source
* Power arduino mega by 5V instead of 12V barrel jack
* See if regulator is heating up
* 