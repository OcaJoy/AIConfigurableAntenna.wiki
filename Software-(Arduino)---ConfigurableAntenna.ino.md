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
- `const int antA_PHASE = 19;`:
- `const int antB_PHASE = 18;`:
- `const int refA_PHASE = 3;`:
- `const int refB_PHASE = 2;`:
- `const int ant_EnaPin = 25;`: 
- `const int ref_EnaPin = 27;`:
- `const int ant_StepPin = 29;`:
- `const int ant_DirPin = 31;`:
- `const int ref_StepPin = 33;`:
- `const int ref_DirPin = 35;`:
- `const int ant1_LimitSwitch = 37;`: Switch that activates when 1st Main Antenna is fully retracted
- `const int ant2_LimitSwitch = 39;`: Switch that activates when 2nd Main Antenna is fully retracted
- `const int ref1_LimitSwitch = 41;`: Switch that activates when 1st Reflector Antenna is fully retracted
- `const int ref2_LimitSwitch = 43;`: Switch that activates when 2nd Reflector Antenna is fully retracted


# Global Variables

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
