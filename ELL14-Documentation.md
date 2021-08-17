### ELL14 Motor

The ELL14 motor by ThorLabs is piezo-electric motor with an angular resolution of 0.002511 degrees per motor pulse.  It’s like a really small, really lightweight stepper motor.  It is used to rotate the polarizer on ULTRASIP to very precise positions.  MATLAB communicates with the motor over serial, specifically a microUSB to USB cable.  It can be accessed through a COM port.

When first plugged in, the motor will calibrate itself, indicated by the red and green lights.  The motor will be ready for operation when the red light shuts off.

More information on the specifics here

### Command Structure