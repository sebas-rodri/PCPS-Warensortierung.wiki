The code running on the Arduino.

[[_TOC_]]

Outline of the procedure:
![warensortierung_groß](uploads/75c9bac98f360213a8430ef829e8b3a0/warensortierung_groß.png)

# Functions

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

## `int lightBarrier()`

Checks the light barriers.

**Returns:** 0 if light barrier is not triggered, else the negative ID of the full box (-1 or -2).

## `int sorting()`

Sorting the package into the right box (Box 1 with least weight)

**Returns:** number of box (1 or 2) or -1 on error.

## `void assignThreshold(char *message)`

Declare the threshold for sorting the packages.

**Parameters:**
- `message`: is the string from which the threshold is to be read.

## `void sendData(char *message)`

Send Data over TCP connection to Raspberry Pi.

**Parameters:**
- `message`: is the data to be send.

## `int checkLight()`

Checks the light barrier and sends message and gives visual output (LED) if triggered.

**Returns:** -1 if triggered, 0 otherwise.

## `void receiveData()`

Listen for incoming connection requests on port 80 and receive messages.

## `void handleRequest(char *message)`

Decipher the message received from Raspberry Pi. Handle requests accordingly.

**Parameters:**
- `message`: is the request to be handled.

## `void loop()`

After the start up, this is the function that's actually run. It runs on a loop.