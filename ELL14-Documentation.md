### ELL14 Motor

The ELL14 motor by ThorLabs is piezo-electric motor with an angular resolution of 0.002511 degrees per motor pulse.  It’s like a really small, really lightweight stepper motor.  It is used to rotate the polarizer on ULTRASIP to very precise positions.  MATLAB communicates with the motor over serial, specifically a microUSB to USB cable.  It can be accessed through a COM port.

When first plugged in, the motor will calibrate itself, indicated by the red and green lights.  The motor will be ready for operation when the red light shuts off.

[More information on operation here](https://www.thorlabs.com/drawings/6fb67126f96f46e8-374F5268-9AC4-589E-E5C7ACC4083C047E/ELL14K-Manual.pdf)

### Command Structure

Commands are 4 bytes long:
1. Device address, single character hex number, 0 by default
2. First character in two character data on what you want the motor to do, example “m” in “ma” or move absolute
3. Second character in two character data on what you want the motor to do, example “a” in “ma” or move absolute
4. Eight hex digits to encode the parameters of the command in bytes 2 and 3, example “00004600”

For position information, byte 4 is to be 8 characters long.  See following sections on how to use each code.

### Command Parameters

Move commands are read as “number of motor pulses” in hex.  To convert degrees to motor pulses, simply multiply the desired angle by 398.22222222 and round.  Pad with zeros for positive numbers until 8 characters long.

### A Note on Negatives

The ELL14 is capable of reading negative positions and encodes a negative code as the two’s compliment of that code but positive.  For example: 0004600 becomes FFFFBA00.

To convert to two’s compliment, subtract F by each digit and add one.  Or more simply, flip each digit across this line and add one:

0 1 2 3 4 5 6 7 **|** 8 9 A B C D E F

For example, 00004600 becomes FFFFB9FF + 1 or FFFFBA00

### Essential ELL14 Commands
* Move Absolute (ma) -> Move the ELL14 to the specified angle relative to the home position
* 