**Table of Contents:**
- [Main Program Description](#Main-Program-Description)
  - [Setup](#Setup)
  - [Main Loop](#Main-Loop)
- [Imports](#Imports)
- [Global Variables](#Global-Variables)
- [Function Definitions](#Function-Definitions)
  - [ControlAntenna(modeInput, lengthInput)](#controlantennamodeinput-lengthinput)
  - [HumanInput()](#humaninput)
  - [LengthToSteps(mode, lengthInput)](#lengthtostepsmode-length)
  - [WaitForArduino()](#waitforarduino)
  - [CommunicationCode()](#communicationcode)

# Main Program Description:
## Setup
The program begins by creating a `Serial` object named `arduino` at port `"/dev/ttyACM0"` with a baudrate of 115200. After opening up the specified serial port, the program waits for the Arduino to finish homing the antennas by waiting for a reply. If the reply received from Arduino not code: 02, the program exits.   
*See the* [Communication Code](https://github.com/OcaJoy/AIConfigurableAntenna/wiki/Communication-Codes) *section of the wiki, for more information on what each code mean*

## Main Loop
The loop begins by either calling the `ControlAntenna (modeInput, lengthInput)` or  the `HumanInput()` function to send instructions to the Arduino. When using either of the functions, the user is required to input the desired mode and the desired absolute length of the antenna.  
*For more info on the modes available, see the* [[Modes of Operation|Modes-of-Operation]].

Once the desired input has been sent, the program waits for a reply from Arduino. The Arduino will then send back data to the Raspberry Pi after it has completed its instruction. The program then reads the reply and determines whether the Arduino successfully performed the instruction or if an error occurred. The last task in the loop is to clear the output buffer to make sure no unintended data will be sent to the Arduino. The program then loops back into asking for another instruction and the cycle continues.   

# Imports:
Program imports Pyserial to create an object that can serially communicate with the Arduino via USB Cable.  
`from serial import Serial`

# Global Variables:
- `port = "/dev/ttyACM0"`:  
Contains the serial port to be communicated with by the `Serial` object

- `baudrate = 115200` (int):  
Contains the value at which baudrate both devices will serially communicate in

- `arduino = Serial(port, baudrate)`:  
The variable containing the object that opens a serial port at the specified port and baudrate  
**It is important that this variable is always named "arduino" as the functions: `ControlAntenna(modeInput, lengthInput)`, `HumanInput()`, `WaitForArduino()`, and `CommunicationCode()` all depend on this variable.**

# Function Definitions:
## `ControlAntenna(modeInput, lengthInput)`
- **Description:**  
Takes the desired mode and desired absolute antenna length that is inputted in the parameters and sends them to the Arduino; it converts inputs into a string, combines them, and then sends the combined string to the Arduino. 

- **Parameters:** 
  - `modeInput` (int): Input an integer from 1-6 to choose the corresponding mode from [[Modes of Operation|Modes-of-Operation]]
  - `lengthInput` (int/float): Input the desired length integer or float depending on the mode listed below
    - `modeInput = 1`: must input a 0
    - `modeInput = 2`: must input a frequency within 326 MHz to 1.314 GHz (integers only)
    - `modeInput = 3`: must input the desired absolute length of the main antenna within 5.7 - 23 centimeters
    - `modeInput = 4`: must input the desired absolute length of the main antenna within 5.7 - 23 centimeters
    - `modeInput = 5`: must input the desired distance of the main antenna holder from center within 6.7 - 23 centimeters
    - `modeInput = 6`: must input the desired absolute distance of the reflector antennas within 6.6 - 18.7 centimeters
- **Returns:** None

## `HumanInput()`
- **Description:**  
Takes a human input via keyboard. This function will check if the values inputted for the desired mode and absolute antenna length are in integers or floats and will keep asking the user to enter again until a valid type is inputted. This function then calls for `ControlAntenna(modeInput, lengthInput)` inputting the desired mode to `modeInput` and the desired absolute antenna length or frequency to the `lengthInput`.  

  This function can be removed when human input is not required.
- **Parameters:** None
- **Returns:** None

## `LengthToSteps(mode, length)`
- **Description:**  
This function subtracts the length inputted by either the minimum length of the Main Antenna, the minimum distance of the Reflector Antennas, or the minimum distance of the Main Antenna Holders from the center based on the mode inputted. The result is then divided by 0.01 to convert the length desired to the amount of motor steps needed. 

  This function makes use of these constants internally:  
    - `LengthToStepsConversion = 0.01` (float):  
Contains the conversion factor of 0.01 centimeters per 1 step of the motor. The desired absolute length of the antenna inputted is divided by this value to get the number of steps needed by the motor to achieve that length.  

    - `MinMainAntennaLength = 5.7` (float):  
Contains the length of the main antenna at its retracted end position in centimeters. When `mode = 3 or 4`, this is subtracted from the input to find the distance left needed for the main antenna motor to travel.

    - `MinMainAntennaHolderDistance = 6.7` (float):  
Contains the distance of the main antenna holders from the center at its retracted end position in centimeters. When `mode = 5`, this is subtracted from the input to find the distance left needed for the main antenna motor to travel. 

    - `MinReflectorAntennaDistance = 6.6` (float):  
Contains the distance of the reflector antenna from the main antenna at its retracted end position in centimeters. When `mode = 6`, this is subtracted from the input to find the distance left needed for the reflector antenna motor to travel. 

- **Parameters:**
  - `mode` (int): Input the desired mode
  - `lengthInput` (int / float): Input the desired absolute length of the antenna
- **Returns:** `motorSteps` (int) 

## `WaitForArduino()`
- **Description:**    
  This function will check the serial input buffer and will loop doing nothing as long as it is empty. The loop only stops when a reply is received from the Arduino. 

- **Parameters:** None
- **Returns:** None

## `CommunicationCode()`
- **Description:**    
Gets the reply of the Arduino and depending on the code, the program either continues its loop or the program exits.  
*For more information on the communication codes sent by the Arduino and what the function will do with it, see* [Communication Code](https://github.com/OcaJoy/AIConfigurableAntenna/wiki/Communication-Codes) *section of the wiki*

- **Parameters:** None
- **Returns:** None