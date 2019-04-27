**Table of Contents:**
- [Main Program Description](#Main-Program-Description)
  - [Setup](#Setup)
  - [Main Loop](#Main-Loop)
- [Include](#Include)
- [Pins](#Pins)
- [Global Variables](#Global-Variables)
- [Function Definitions](#Function-Definitions)
  - [EnableMotors(bool state)](#enablemotorsbool-state) 
  - [AntennaHome()](#antennahome)
  - [antEncoder()](#antencoder)
  - [refEncoder()](#refencoder)
  - [StepsCalc(unsigned long freq)](#stepscalcunsigned-long-freq)
  - [MoveMotor(long ReqStep, int Motor, int StepPin, int DirPin)](#movemotorlong-reqstep-int-motor-int-steppin-int-dirpin)

# Main Program Description
## Setup
Before the main loop of the program begins, the Arduino sets up by determining which of the pins used are inputs and outputs. It then attaches an interrupt to the pins connected to the encoders of the main antennas and reflector antennas. This means that an interrupt will occur when the encoders of the main antennas or the reflector antennas detect a rotation, which will then increment the value that stores how much the motor has rotated in steps. Next, it opens up a serial connection with a baudrate the same as the Raspberry Pi to communicate with it. Lastly, the Arduino homes all the antennas and sends a message to the Raspberry Pi when it is done.

## Main Loop
The main loop always checks the serial input buffer if there is a message from the Raspberry Pi. If there is a message, the instruction from the Raspberry Pi is extracted and broken down into two different variables; One variable contains the mode the Arduino will perform, and the other variable contains the frequency desired or the desired step the motor needs to rotate to. 

The program performs the following depending on the mode inputted:
  - 1: Home Antennas:  
Home all antennas.
  
  - 2: Move Antennas based on Inputted Frequency:  
Calculates the steps the motor needs to rotate to and moves the motor to shorten or extend the antenna to the frequency it needs to tune to. The reflector antennas are then moved to a distance equal to the length of the main antenna.

  - 3: Move the Antennas based on the Inputted Length:  
Moves the main antenna to the desired length and then moves the reflector antenna to the distance equal to the main antenna length.

  - 4: Moves Only the Main Antenna to the Inputted Length:   
Moves only the main antenna to the desired length. The distance of the reflector antennas remains in their previous distance.

  - 5: Moves Only the Main Antenna Holders to Inputted Distance from Center:
Moves only the main antenna holders to the desired distance from the center. The distance of the reflector antennas remains in their previous distance.

  - 6: Moves Only the Reflector Antenna to the Inputted Distance:  
Moves only the reflector antennas to the desired distance. The length of the main antennas remains in their previous length.

For modes 2-6, the Arduino will always check if the inputted frequency or length is within the capability of the Configurable Antenna. If it is within its capability, the Arduino does its task and sends a code of "01" back to the Raspberry Pi that it has completed its task and is ready for another one. If it is not within its capability, it sends an error code to the Raspberry Pi.  
*See the* [Communication Code](https://github.com/OcaJoy/AIConfigurableAntenna/wiki/Communication-Codes) *page of the wiki for more information*

# Include
The program includes the AccelStepper Library that gives instructions to the motor driver to move the motor.  
`# include < AccelStepper.h >`

# Pins
The value contained is the Arduino Pin Number it is connected to. 
- `const int antA_PHASE = 3;`: Pin of the main antenna encoder that triggers the interrupt 
- `const int antB_PHASE = 30;`: Pin of the main antenna encoder that determines the direction the encoder is revolving in
- `const int refA_PHASE = 2;`: Pin of the reflector antenna encoder that triggers the interrupt
- `const int refB_PHASE = 31;`: Pin of the reflector encoder that determines the direction the encoder is revolving in
- `const int ant_EnaPin = 24;`: Enable pin of the motor driver of the main antenna motor
- `const int ref_EnaPin = 25;`: Enable pin of the motor driver of the reflector antenna motor
- `const int ant_StepPin = 26;`: Pin of the motor driver that controls the rotation of the main antenna motor
- `const int ant_DirPin = 28;`: Pin of the motor driver that controls the rotation direction of the main antenna motor
- `const int ref_StepPin = 27;`: Pin of the motor driver that controls the rotation of the reflector antenna motor
- `const int ref_DirPin = 29;`: Pin of the motor driver that controls the rotation direction of the main antenna motor
- `const int ant1_LimitSwitch = 33;`: Switch that activates when 1st Main Antenna is fully retracted
- `const int ant2_LimitSwitch = 35;`: Switch that activates when 2nd Main Antenna is fully retracted
- `const int ref1_LimitSwitch = 37;`: Switch that activates when 1st Reflector Antenna is fully retracted
- `const int ref2_LimitSwitch = 39;`: Switch that activates when 2nd Reflector Antenna is fully retracted

# Global Variables
- `const long freqMIN = 326000000;`:  
The minimum frequency that the antenna can extend to (320 MHz)

- `const long freqMAX = 1314000000;`:  
The maximum frequency that the antenna can shorten to (1.6 GHz)

- `const int motorSpeed = 1000;`:  
The speed of the motor in steps per second (with a 400 stepper motor the speed would be 3 revolutions per second)

- `unsigned long frequency;`:  
Stores the frequency inputted by the user

- `String dataInput;`:  
Contains the combined data taken from the Raspberry Pi for which mode to use and the desired step the motor needs to be

- `char modeInput;`:  
Contains the instruction on which mode the Arduino must move the motor in

- `long ant_ReqStep;`:  
Contains the required motor steps the main antenna motor needs to move to reach the desired length 

- `long ref_ReqStep;`:  
Contains the required motor steps the reflector antenna motor needs to move to reach the desired length

- `long ant_ENC = 0;`:  
Contains the main antenna encoder value (Positive values are how many steps the motor has rotated counter-clockwise)

- `long ref_ENC = 0;`:  
Contains the reflector antenna encoder value (Positive values are how many steps the motor has rotated counter-clockwise)

- `float c = 299792458;`:  
Contains the speed of light in meters, used for calculating the required length of a single dipole with a given frequency

- `float AntennaLengthMIN = 5.7;`:  
Contains the minimum length of the main antenna in centimeters

- `float coversionValue = 0.01;`:  
Conversion value used to convert the length needed in centimeters to steps needed

# Function Definitions

## `EnableMotors(bool state)`
- **Description:**  
Enables or disables both the main antenna and reflector antenna motors depending on the inputted `state`. 

- **Parameters:**
  - `bool state`: an input that determines if both motors are enabled or disabled
    - `state = 0` - Enables both motors
    - `state = 1` - Disables both motors
- **Returns:** void

## `AntennaHome()`
- **Description:**  
Moves the main antenna and reflector antennas back to their retracted end position at a lower speed. This function makes use of the inputs of the 4 microswitches: `const int ant1_LimitSwitch`, `const int ant2_LimitSwitch`, `const int ref1_LimitSwitch`, and `const int ref2_LimitSwitch` to check if all the antennas are homed properly.  
If either one of the main antenna microswitches is not activated after homing, then there is a misstep in the belt system of the main antenna.   
If either one of the reflector antenna microswitches is not activated after homing, then there is a misstep in the gear system of the reflector antenna.  
If antennas are homed properly, the function sends a code "02" to the Raspberry Pi.

- **Parameters:** None
- **Returns:** void

## `antEncoder()`
- **Description:**  
This function is called when the main antenna encoder triggers an interrupt when it detects a step in the motor. It increases the `long ant_ENC` encoder value by 1 when the motor is stepped once counter-clockwise and decreases the value by 1 when the motor is stepped once clockwise.

- **Parameters:** None
- **Returns:** None

## `refEncoder()`
- **Description:**  
This function is called when the reflector antenna encoder triggers an interrupt when it detects a step in the motor. It increases the `long ref_ENC` encoder value by 1 when the motor is stepped once counter-clockwise and decreases the value by 1 when the motor is stepped once clockwise.

- **Parameters:** None
- **Returns:** void

## `StepsCalc(unsigned long freq)`
- **Description:**  
Calculates the length the main antennas need to extend/retract into based on the frequency inputted by subtracting the main antenna length desired with the main antenna length at minimum frequency. The remaining length, which is the length the main antenna needs to extend/retract into, is converted into motor steps.

- **Parameters:**  
  - `unsigned long freq`: the frequency the antenna has to shorten/elongate into to tune to
- **Returns:** 
  - `long steps`: returns the number of steps the main motor antenna needs to be at to achieve the targetted frequency.4  

## `MoveMotor(long ReqStep, int Motor, int StepPin, int DirPin)`
- **Description:**  
Moves the specified motor based on the direction and step pin inputted to the desired steps based on the required steps inputted. The encoder variable is used to check the current position of the antenna to see if it needs to shorten or extend to the required step.   
This function uses commands from the [AccelStepper Library](https://www.airspayce.com/mikem/arduino/AccelStepper/classAccelStepper.html) to send instructions to the motor driver to move the motor.

- **Parameters:**  
  - `long ReqStep`: the number of steps the motor is required to move
  - `int Motor`: determines which encoder value to use
    - `Motor = 1`: Uses the Main Antenna Motor Encoder
    - `Motor = 2`: Uses the Reflector Antenna Motor Encoder
  - `int StepPin`: the pin of the motor driver that controls the motor 
  - `int DirPin`: the pin of the motor driver that controls the direction of the motor
  - `long Encoder`: encoder variable of the desired motor to be moved 
- **Returns:** void
