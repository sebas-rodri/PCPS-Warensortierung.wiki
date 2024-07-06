![warensortierung_flussdiagramm](uploads/12e43c71039e32e89d00e98457527e6c/warensortierung_flussdiagramm.png)

Functions:

[[_TOC_]]

## `char* assembleData(char message, float weight)`

Assembling a string to send to the Raspberry Pi from a message and a weight.

Parameters: 
- message: is either a number representing a command or a character representing an error message.
- weight: is the weight of the packet.

Returns: the message and weight assembled into a string. Example: "1/ 059"

## int setUpWiFi()

## void startUpScale()

## void setup()

## float scale()

## int lightBarrier()

## char sorting()

## void sendData(char* message)

## char* receiveData()

## void loop()