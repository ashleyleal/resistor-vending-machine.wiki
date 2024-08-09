## Schematic
![DispenserSchematic](https://github.com/user-attachments/assets/c9350f2e-c654-4468-a300-650385e4173b)


## Parts

### DC Power Jack (DC005)
![image](https://github.com/user-attachments/assets/8c034411-3827-47f6-8b9b-f256c42152a7)

### Push Button (AE1027)
![image](https://github.com/user-attachments/assets/0d84292e-ed84-45ad-b99e-aebf6d2a15a2)


## Connections
![image](https://github.com/user-attachments/assets/83345883-c815-40cb-963b-8d4ce3e892c8)


## Electrical Build Plan

### Power Supply Connections
![(INDIVIDUAL)PowerSupplyConnections (1)](https://github.com/user-attachments/assets/38deca2e-0046-472f-a374-aae22a9024f6)


### Servo calibration
Before doing anything, please ensure that the servo motors actually rotate properly, and are in sync with each other when they rotate. Otherwise, the motors might not be able to cut the resistor tape properly. 
This part is not fun! Use [firmware/nano/servoCalibration.ino](https://github.com/ashleyleal/resistor-vending-machine/blob/master/firmware/nano/servoCalibration.ino) 
> Do not use M2 Screws to attach servo motors to the blade holder, these screws are really easy to strip and make it hard to readjust the position of the motors once tightened. Instead, use the screws that came with the servo motor attachments.

### Configuring Stepper Motor Driver
