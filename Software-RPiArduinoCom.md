**Table of Contents:**
- [Imports](#Imports)
- [Global Variables](#Global-Variables)
- [Function Definitions](#Function-Definitions)
  - ControlAntenna(modeInput, lengthInput)
  - HumanInput()
  - LengthToSteps(lengthInput, conversionValue)
  - WaitForArduino()
- [Main Program Description](#Main-Program-Description)

# Imports:
Program imports Pyserial to create an object that can serially communicate with the Arduino via USB Cable.  
`from serial import Serial`

# Global Variables:
- `port = "/dev/ttyACM0"`:  
Contains the serial port to be communicated with by the `Serial` object

- `baudrate = 115200`:  
Contains the value at which baudrate both devices will serially communicate in

- `arduino = Serial(port, baudrate)`:  
The variable containing the object that opens a serial port at the specified port and baudrate

- `LengthToStepsConversion = 0.01`:  
Contains the conversion factor of 0.01 centimeters per 1 step of the motor. The desired absolute length of the antenna inputted is divided by this value to get the amount of steps needed by motor to achieve that length.  

- `MinMainAntennaLength`:  
Contains the length of the main antenna at its retracted end position. This is subtracted from the desired absolute antenna length to find the distance left needed for the main antenna motor to travel.

- `MinReflectorAntennaDistance`:  
Contains the distance of the reflector antenna from the main antenna at its retracted end position. This is subtrated from the desired absolute reflector distance to find the distance left needed for the reflector antenna motor to travel. 

# Function Definitions:
## `ControlAntenna(modeInput, lengthInput)`
- **Parameters:** 
  - `modeInput` (int): Input an integer from 1-5 to choose the corresponding mode
  - `lengthInput` (int/float): Input an integer or float value of the desired absolute length of the antenna in centemeters. Defaults to 0 if nothing is inputted for this.
- **Returns:** None
- **Description:**  
  The `modeInput` determines what mode the arduino will perform:
  - 1: Homes both the main and reflector antennas, `lengthInput` is defaulted to 0
  - 2: Moves both main and reflector antennas to the desired absolute length based on the frequency inputted (320 MHz - 1.6 GHz), `lengthInput` must not be a float value for this mode
  - 3: Moves both main and reflector antennas to the desired absolute length based on `lengthInput`
  - 4: Moves only the main antenna to the desired absolute length based on `lengthInput`
  - 5: Moves only the reflector antenna to the desired absolute length based on `lengthInput`  

  *For modes 3-5, the* `lengthInput` *is calculated into required motor steps by calling the* `LengthToSteps(lengthInput, conversionValue)` *function.*  
 
  Both the mode input and the length input are converted into a string, combined, and sent to the Arduino 

## `HumanInput()`
- **Parameters:** None
- **Returns:** None
- **Description:**  
  Takes the a human input via keyboard. This function will check if the values inputted for the desired mode and absolute antenna length are in integers or floats and will keep asking the user to enter again until a valid type is inputted. This function then calls for `ControlAntenna(modeInput, lengthInput)` inputting the desired mode to `modeInput` and the desired absolute antenna length or frequency to the `lengthInput`.  

  This function can be removed when human input is not required.

## `LengthToSteps(lengthInput, conversionValue)`
- **Parameters:**
  - `lengthInput` (int / float): Input the desired 
  - `conversionValue` (float):  
- **Returns:** `motorSteps` (int) 
- **Description:**  

## `WaitForArduino()`
- **Parameters:** None
- **Returns:** None
- **Description:**    
  This program will check the serial input buffer and will loop doing nothing as long as it is empty. The loop only stops when a reply is received from the Arduino. 

# Main Program Description:
The program begins by creating a `Serial` object named `arduino` at port `"/dev/ttyACM0"` with a baudrate of 115200. After opening up the specified serial port, the program then waits for a reply from Arduino sinaling that it is finished homing and ready to recieve instructions.

When the Arduino is ready to recieve instructions, either `ControlAntenna (modeInput, lengthInput)` or `HumanInput()` command is used to send a desired input to the Arduino. 

Once the desired input has been sent, the program waits for a reply from Arduino once it has finished its command. The program then reads the reply and determines whether the Arduino successfully performed the instruction or if an error occured. The program flushes once more to clear the input buffer and loops back into asking for another instruction.   



