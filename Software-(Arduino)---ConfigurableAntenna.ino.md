**Table of Contents:**
- [Main Program Description](#Main-Program-Description)
- [Include](#Include)
- [Pins](#Pins)
- [Global Variables](#Global-Variables)
- [Setup](#Setup)
- [Function Definitions](#Function-Definitions)
  - [EnableMotors(bool state)](#enablemotorsbool-state) 
  - [AntennaHome()](#antennahome)
  - [antEncoder()](#antencoder)
  - [refEncoder()](#refencoder)
  - [StepsCalc(unsigned long freq)](#stepscalcunsigned-long-freq)
  - [MoveMotor(long ReqStep, long StepPin, int DirPin, long Encoder)](#movemotorlong-reqstep-long-steppin-int-dirpin-long-encoder)

# Main Program Description

# Include
The program includes the AccelStepper Library that gives the ability to move the motor through the motor drivers.  
`# include < AccelStepper.h >`

# Pins
The value contained is the Arduino Pin Number it is connected to. 
- `const int antA_PHASE = 19;`: Pin of the main antenna encoder that triggers the interrupt 
- `const int antB_PHASE = 18;`: Pin of the main anetnna encoder that determines the direction the encoder is revolving
- `const int refA_PHASE = 3;`: Pin of the reflector antenna encoder that triggers the interrupt
- `const int refB_PHASE = 2;`: Pin of the reflector encoder that determiens the direction the encoder is revolving
- `const int ant_EnaPin = 25;`: Enable pin of the motor driver of the main antenna motor
- `const int ref_EnaPin = 27;`: Enable pin of the motor driver of the reflector antenna motor
- `const int ant_StepPin = 29;`: Pin of the motor driver that controls the rotation of the main antenna motor
- `const int ant_DirPin = 31;`: Pin of the motor driver that controls the rotation direction of the main antenna motor
- `const int ref_StepPin = 33;`: Pin of the motor driver that controls the rotation of the reflector antenna motor
- `const int ref_DirPin = 35;`: Pin of the motor driver that controls the rotation direction of the main antenna motor
- `const int ant1_LimitSwitch = 37;`: Switch that activates when 1st Main Antenna is fully retracted
- `const int ant2_LimitSwitch = 39;`: Switch that activates when 2nd Main Antenna is fully retracted
- `const int ref1_LimitSwitch = 41;`: Switch that activates when 1st Reflector Antenna is fully retracted
- `const int ref2_LimitSwitch = 43;`: Switch that activates when 2nd Reflector Antenna is fully retracted

# Global Variables
- `const long freqMIN = 320000000;`:  
The minimum frequency that the antenna can extend to (320 MHz)

- `const long freqMAX = 1600000000;`:  
The maxamium frequency that the antenna can shorten to (1.6 GHz)

- `const int motorSpeed = 1200;`:  
The speed of the motor in steps per second (with a 400 stepper motor the speed would be 3 revolutions per second)

- `unsigned long frequency;`:  
Stores the frequency inputted by the user

- `String dataInput;`:  
Contains the combined data for which mode to use and the target step the moter needs to be at

- `char modeInput;`:  
Contains the instruction on which mode the Arduino must move the motor in

- `long ant_ReqStep;`:  
Contains the required motor steps the main antenna motor needs to move to reach the desired length 

- `long ref_ReqStep;`:  
Contains the required motor steps the reflector antenna motor needs to move to reach the desired length

- `long ant_ENC = 0;`:  
Contains the main antenna encoder value (Positive Values are CCW & Negative Valeus are CW)

- `long ref_ENC = 0;`:  
Contains the reflector antenna encoder value (Positive Values are CCW & Negative Valeus are CW)

# Setup

# Function Definitions

## `EnableMotors(bool state)`
- **Description:**

- **Parameters:** None
- **Returns:** None

## `AntennaHome()`
- **Description:**

- **Parameters:** None
- **Returns:** None

## `antEncoder()`
- **Description:**

- **Parameters:** None
- **Returns:** None

## `refEncoder()`
- **Description:**

- **Parameters:** None
- **Returns:** None

## `StepsCalc(unsigned long freq)`
- **Description:**

- **Parameters:** None
- **Returns:** None

## `MoveMotor(long ReqStep, long StepPin, int DirPin, long Encoder)`
- **Description:**

- **Parameters:** None
- **Returns:** None
