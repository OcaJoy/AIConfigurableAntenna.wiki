*Table of Contents:*
- [Imports](#Imports)
- [Global Variables](#Global-Variables)
- [Function Definitions](#Function-Definitions)
  - [ControlAntenna(modeInput, lengthInput)](#ControlAntenna(modeInput,-lengthInput))
  - [HumanInput()](#HumanInput())
  - [LengthToSteps(lengthInput, conversionValue)](#LengthToSteps(lengthInput,-conversionValue))
  - [WaitForArduino()](#WaitForArduino())
- [Main Program Description](#Main-Program-Description)

## Imports:
Program imports Pyserial to create an object that can serially communicate with the Arduino via USB Cable.  
`from serial import Serial`

## Global Variables:
- `port = "/dev/ttyACM0"`:  
Contains the serial port to be communicated with by the `Serial` object

- `baudrate = 115200`:  
Contains the value at which baudrate both devices will serially communicate in

- `arduino = Serial(port, baudrate)`:  
The variable containing the object that opens a serial port at the specified port and baudrate

- `LengthToStepsConversion = 0.01`:  
The variable that contains the conversion factor of 0.01 centimeters per 1 step of the motor. The desired absolute length of the antenna inputted is divided by this value to get the amount of steps needed by motor to achieve that length.  

## Function Definitions:
### `ControlAntenna(modeInput, lengthInput)`

### `HumanInput()`

### `LengthToSteps(lengthInput, conversionValue)`

### `WaitForArduino()`


## Main Program Description:
The program begins by creating a `Serial` object named `arduino` at port `"/dev/ttyACM0"` with a baudrate of 115200. The input is then flushed right after clear the input buffer in case any stary data is recieved by accident. After opening up the specified serial port, the program then waits for a reply from Arduino sinaling that it is finished homing and ready to recieve instructions.

When the Arduino is ready to recieve instructions, either `ControlAntenna (modeInput, lengthInput)` or `HumanInput()` command is used to send a desired input to the Arduino. 

Once the desired input has been sent, the program waits for a reply from Arduino once it has finished its command. The program then reads the reply and determines whether the Arduino successfully performed the instruction or if an error occured. The program flushes once more to clear the input buffer and loops back into asking for another instruction.   



