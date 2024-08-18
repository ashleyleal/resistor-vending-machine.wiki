## Schematic
![DispenserSchematic](https://github.com/user-attachments/assets/c9350f2e-c654-4468-a300-650385e4173b)

## Hardcoded Dispensing Unit perfboard
![HardcodedDispenser (1)](https://github.com/user-attachments/assets/0b3a3bb6-d9fa-4a34-83dc-4efaffb32514)
[Alternate Link](https://docs.google.com/drawings/d/1TjgW14faTTWHNVXI-7qfxGYfg3Wzy-PocOJlE5yofxc/edit?usp=sharing)\\

Use this perfboard with [hardcodedHardcodedDispenser.ino](https://github.com/ashleyleal/resistor-vending-machine/blob/master/firmware/nano/hardcodedHardcodedDispenser.ino) (activated by push button) or [dispenser.ino](https://github.com/ashleyleal/resistor-vending-machine/blob/master/firmware/nano/dispenser.ino) (for SPI capabilities) or [LEDFlash.ino](https://github.com/ashleyleal/resistor-vending-machine/blob/master/firmware/nano/LEDFlash.ino) (for SPI only; only LED)

## Parts

### DC Power Jack (DC005)
![image](https://github.com/user-attachments/assets/8c034411-3827-47f6-8b9b-f256c42152a7)

### Push Button (AE1027)
![image](https://github.com/user-attachments/assets/0d84292e-ed84-45ad-b99e-aebf6d2a15a2)


## Integration
![image](https://github.com/user-attachments/assets/83345883-c815-40cb-963b-8d4ce3e892c8)
(units in mm)

## Electrical Build Plan

### Power Supply Connections
Use crimp connectors and 16 gauge wires to make the following connections:
![(INDIVIDUAL)PowerSupplyConnections (1)](https://github.com/user-attachments/assets/38deca2e-0046-472f-a374-aae22a9024f6)

### Servo calibration
Before doing anything, please ensure that the servo motors actually rotate properly, and are in sync with each other when they rotate. Otherwise, the motors might not be able to cut the resistor tape properly. 
Adjusting the positioning of the motors is not fun! Use [firmware/nano/servoCalibration.ino](https://github.com/ashleyleal/resistor-vending-machine/blob/master/firmware/nano/servoCalibration.ino) to help you through this process.
> Do not use M2 Screws to attach servo motors to the blade holder, these screws are really easy to strip and make it hard to readjust the position of the motors once tightened. Instead, use the screws that came with the servo motor attachments.

### Configuring Stepper Motor Driver
Before using the DRV8825 stepper motor driver with the stepper motor, it's crucial to set the VREF, which determines the maximum current supplied to the motor. The simplest way to adjust VREF is by using a multimeter. You can attach an alligator clip to the screwdriver you’re using to turn the adjustment screw on the DRV8825. This setup allows you to measure the VREF directly while making the adjustment, ensuring accurate control of the current limit.

> This driver overheats very very easily, make sure to use the provided heatsink.

The VREF for the motor we are using (NEMA 17) is 0.6V (which was determined using the formula: 
$V_{\text{REF}} = \frac{I_{\text{max}}}{2} = \frac{1.2}{2} = 0.6 \text{V}$

