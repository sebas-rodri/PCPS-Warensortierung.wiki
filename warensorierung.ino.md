![warensortierung_flussdiagramm](uploads/12e43c71039e32e89d00e98457527e6c/warensortierung_flussdiagramm.png)

Functions:

[[_TOC_]]

## `char *assembleData(char message, float weight)`

Assembling a string to send to the Raspberry Pi from a message and a weight.

**Parameters:** 
- `message`: is either a number representing a command or a character representing an error message.
- `weight`: is the weight of the packet.

**Returns:** the message and weight assembled into a string. Example: "1/ 059"

## `void setUpWiFi()`

Set up the Wi-Fi connection to the Raspberry Pi.

## `void startUpScale()`

Start up the scale.

## `void setup()`

This code runs once on start up of the Arduino. The sensors are declared and all set up functions are called.

## `float scale()`

Reads out the scale.

**Returns:** weight on the scale in gram.

## `void lightBarrier()`

Checks the light barriers. If a barrier is blocked, send the appropriate message to the Raspberry Pi and listen for further instruction.

## `char sorting()`

Sorting the package into the right box (Box 1 with least weight)

**Returns:** number of box (1 or 2) or terminates program with error.

## `void assignThreshold(char *message)`

Declare the threshold for sorting the packages.

**Parameters:**
- `message`: is the string from which the threshold is to be read.

## `void sendData(char *message)`

Send Data over TCP connection to Raspberry Pi.

**Parameters:**
- `message`: is the data to be send.

## `void receiveData()`

Listen for incoming connection requests on port 80 and receive messages.

## `void handleRequest(char *message)`

Decipher the message received from Raspberry Pi. Handle requests accordingly.

**Parameters:**
- `message`: is the request to be handled.

## `void loop()`

After the start up, this is the function that's actually run. It runs on a loop.