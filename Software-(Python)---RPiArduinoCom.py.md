**Table of Contents:**
- [Main Program Description](#Main-Program-Description)
  - [Setup](#Setup)
  - [Main Loop](#Main-Loop)
- [Imports](#Imports)
- [Global Variables](#Global-Variables)
- [Function Definitions](#Function-Definitions)
  - [ControlAntenna(modeInput, lengthInput)](#controlantennamodeinput-lengthinput)
  - [HumanInput()](#humaninput)
  - [LengthToSteps(mode, lengthInput, conversionValue)](#lengthtostepsmode-length-conversionvalue)
  - [WaitForArduino()](#waitforarduino)
  - [CommunicationCode()](#communicationcode)

# Main Program Description:
## Setup
The program begins by creating a `Serial` object named `arduino` at port `"/dev/ttyACM0"` with a baudrate of 115200. After opening up the specified serial port, the program waits for the Arduino to finish homing the antennas by waiting for a reply. If the reply received from Arduino not code: 02, the program exits.   
*See the* [Communication Code](https://github.com/OcaJoy/AIConfigurableAntenna/wiki/Communication-Codes) *section of the wiki, for more information on what each code mean*

## Main Loop
The loop begins by either calling the `ControlAntenna (modeInput, lengthInput)` or  the `HumanInput()` function to send instructions to the Arduino. When using either of the functions, the user is required to input the desired mode and the desired absolute length of the antenna.  
*For more info on the modes available, see the* `modeInput` *parameter of the* [`ControlAntenna(modeInput, lengthInput)`](#controlantennamodeinput-lengthinput) *function*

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

- `LengthToStepsConversion = 0.01` (float):  
Contains the conversion factor of 0.01 centimeters per 1 step of the motor. The desired absolute length of the antenna inputted is divided by this value to get the number of steps needed by the motor to achieve that length.  

- `MinMainAntennaLength = 5.6` (float):  
Contains the length of the main antenna at its retracted end position in centimeters. This is subtracted from the desired absolute antenna length to find the distance left needed for the main antenna motor to travel.

- `MinReflectorAntennaDistance = 4.51` (float):  
Contains the distance of the reflector antenna from the main antenna at its retracted end position in centimeters. This is subtracted from the desired absolute reflector distance to find the distance left needed for the reflector antenna motor to travel. 

# Function Definitions:
## `ControlAntenna(modeInput, lengthInput)`
- **Description:**  
Takes the desired mode and desired absolute antenna length that is inputted in the parameters and sends them to the Arduino; it converts inputs into a string, combines them, and then sends the combined string to the Arduino. 

- **Parameters:** 
  - `modeInput` (int): Input an integer from 1-5 to choose the corresponding mode
    - **1**: Homes both the main and reflector antennas
    - **2**: Moves the main and then the reflector antennas to the desired length based on the frequency inputted
    - **3**: Moves the main and then the reflector antennas to the desired absolute length based on `lengthInput`
    - **4**: Moves only the main antenna to the desired absolute length based on `lengthInput`
    - **5**: Moves only the reflector antenna to the desired absolute length based on `lengthInput` 
  - `lengthInput` (int/float): Input the desired length integer or float depending on the mode listed below
    - `modeInput = 1`: must input a 0
    - `modeInput = 2`: must input an frequency within 320 MHz to 1.6 GHz (integers only)
    - `modeInput = 3`: must input the desired absolute length of the main antenna within 5.6 - 23 centimeters
    - `modeInput = 4`: must input the desired absolute length of the main antenna within 5.6 - 23 centimeters
    - `modeInput = 5`: must input the desired absolute distance of the reflector antennas within 4.51 - 24 centimeters
- **Returns:** None

## `HumanInput()`
- **Description:**  
Takes a human input via keyboard. This function will check if the values inputted for the desired mode and absolute antenna length are in integers or floats and will keep asking the user to enter again until a valid type is inputted. This function then calls for `ControlAntenna(modeInput, lengthInput)` inputting the desired mode to `modeInput` and the desired absolute antenna length or frequency to the `lengthInput`.  

  This function can be removed when human input is not required.
- **Parameters:** None
- **Returns:** None

## `LengthToSteps(mode, length, conversionValue)`
- **Description:**  
This function subtracts the desired absolute length of the antenna with the minimum length of the antenna or the minimum distance of the reflector from the main antenna depending on the mode chosen to get the remaining distance. The remaining distance is then converted into the targeted steps the motor needs to take.  
This function uses the constant floats `MinMainAntennaLength`, `MinReflectorAntennaDistance`, `LengthToStepsConversion`.

- **Parameters:**
  - `mode` (int): Input the desired mode
  - `lengthInput` (int / float): Input the desired absolute length of the antenna
  - `conversionValue` (float):  Uses the set value of `LengthToStepsConversion` to convert the remaining length needed to reach the desired absolute length of the antenna into motor steps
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