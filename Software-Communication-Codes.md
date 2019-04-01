# Communication Codes:
The codes that will be sent by the Arduino depending on the success or failure of its performance.

- **00**: ERROR: Mode inputted not valid  
This code is sent when the mode inputted is not one of the 5 modes available

- **01**: Antenna ready  
This code is sent when the Arduino successfully moved the main antennas and the reflector antennas to the desired length. 

- **02**: Antenna homed  
This code is sent when the Arduino successfully homed all the antennas

- **03**: ERROR: Misstep in the belt system of the main antennas  
This code is sent when 1 of the 2 switches that checks if the main antennas are homed is not activated to notify that there is a misstep in the belt system of the main antenna. The Raspberry Pi program exits so that the belt system can be readjusted. 

- **04**: ERROR: Misstep in the gear system of the reflector antennas.
This code is sent when 1 of the 2 switches that check if the reflector antennas are homed is not activated to notify that there is a misstep in the gear system of the reflector antenna. The Raspberry Pi program exits so that the gear system can be readjusted.

- **05**: ERROR: Frequency inputted is not within the capability of antennas.  
This code is sent to notify that the inputted frequency is not within 320 MHz - 1.6 GHz

- **06**: ERROR: Desired antenna length inputted is not within the capability of antennas.    
This code is sent to notify that the inputted antenna length is not within its range 

## How the Arduino sends the codes to the Raspberry Pi:
The Arduino uses the `Serial.write()` command to send the code in bytes. The Arduino uses a total of 2 bytes for sending the communication code to the Raspberry Pi.

## How the Raspberry Pi reads the received codes:
The Raspberry Pi uses the `.read(2)` command of Pyserial to read the 2 incoming bytes of the communication code. 
If the Raspberry Pi receives a code that is not 00-06, the Raspberry Pi program exits because there is an unforeseen communication error.  