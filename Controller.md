 ## Schematic
![MasterMCU Circuit_schem](https://github.com/user-attachments/assets/2a134ed9-ef38-4a41-91e9-d664a22b1843)
[Alternate Link](https://drive.google.com/file/d/1PTRFA7orDbhpR68M9DM0w5tdkFnm9B4I/view?usp=drive_link)

 ## Parts

## Integration
The circuit is implemented as a shield for the Arduino Mega.
![IMG_7740](https://github.com/user-attachments/assets/0e5ac586-43aa-433d-bd85-efefaff05120)
[Alternate Link](https://drive.google.com/file/d/1baM0h1a7gKt9opSZqQ0EY44bQpeh1koi/view?usp=sharing)

### Color Coding
Please use this color coding for wires, push buttons, and LEDs (PLS)

* Black: Reset buttons, ground wires
* White: Controller
* Red: Dispenser A
* Blue: Dispenser B
* Yellow: Dispenser C
* Green: Dispenser D

This will make debugging easier later on when there are a lot of wires (especially for SPI).

### SPI
![image](https://github.com/user-attachments/assets/fb1c87b3-9563-4586-9ee2-2c8d37160a99)
[Alternate Link](https://docs.google.com/drawings/d/14RUsJIkmtzeV4UvrQMYJQhRkGmRPV_yoQ6Ng85b-HTI/edit?usp=sharing)

### Onboard 
![ControllerPeripherals](https://github.com/user-attachments/assets/c0bd0aeb-9136-4fcb-a9e1-9d8fe05227d4)

## Electrical Build Plan

1. Connect shield to Arduino Mega
2. Attach keypad and LCD (arrow side of ribbon connector facing away from USB)
3. Connect 12V to VIN via barrel jack on Arduino Mega. Use male DC power jack to screw terminal connector with wires to connect it to the 12V terminal block 
4. Connect each dispenser SPI cables to SPI male headers on shield (pls follow [color coding](https://github.com/ashleyleal/resistor-vending-machine/wiki/Controller#color-coding))

### Power Supply Connections
![PowerSupplyConnections](https://github.com/user-attachments/assets/c929afea-8e1b-4875-9702-2f3645e01275)
[Alternate Link](https://docs.google.com/drawings/d/1TB5w3HRfUyx0KtH2y7wi5C8mRHcRofU02KFzAybQS6w/edit?usp=sharing)
Ideally attach the terminal blocks to a flat surface so they are constrained and there is less risk of a short

## User Interface
### Flowchart
![UIFlowchart drawio](https://github.com/user-attachments/assets/fe809d0e-07bf-4e7b-8614-018c69814988)
[Alternate Link](https://drive.google.com/file/d/10kqOMLeVP0FvyFrOCCNXXmn1-oHxC4T8/view?usp=sharing)

### LCD

### Keypad
If you are wondering why this keypad looks so janky, see [here](https://github.com/ashleyleal/resistor-vending-machine/wiki/Troubleshooting#not-registering-keys-on-keypad.)

## Code

### Finite State Machine

### LCD Sweep
Wrote a sweep function to "sweep" through the text if it is too long to fit on the display. This function is non-blocking so it doesn't affect key registering (this is a double edged sword cos it makes it difficult to display transition messages)

### Timeout System
When the user hasn't inputted anything in 5 minutes, the state resets back to idle. Any button press, even "invalid" ones can prevent timeout. The timeout period may be changed.

### SPI Communication
The controller sends the resistor quantity to the dispensers via two bytes. First byte is higher order bits and second byte is lower order bits. I think I will change this to only one byte later on cause two bytes is very overkill 💀. SPI signals to Nanos can be tested using LEDFlash.ino on Nanos (with controller.ino on Mega)

## Mechanical

Use 2"x2" lumber to build frame of vending machine, then attach laser cut 1/8" panels inside and outside for facade and internal support.

Links:

Wood: [2-inch x 2-inch x 8-ft SPF Premium 2Btr Grade Lumber](https://www.homedepot.ca/product/2-inch-x-2-inch-x-8-ft-spf-premium-2btr-grade-lumber/1000173732?rrec=true)

Consider 1x2" wood as well: [1-inch x 2-inch x 8-ft SPF Premium 2Btr Grade Lumber
](https://www.homedepot.ca/product/1-inch-x-2-inch-x-8-ft-spf-premium-2btr-grade-lumber/1000173739)

Wood Screws:

Support L brackets: