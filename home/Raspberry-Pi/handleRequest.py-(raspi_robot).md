Receives messages from raspi-backend docker and forwards commands to the robot.

[[_TOC_]]

Outline of the procedure:
![handleRequest_robot](uploads/ddd7c64480e4e039947fa6dc5fe531f1/handleRequest_robot.png)

# Functions

## `__init__(self, host, port)`

Initializes own IP as host, the port to listen on and connection with the robot.

**Parameters:**
- `host` (str): Own IP address.
- `port` (int): Port to listen on.

## `start_server(self)`

Open a server and start listening.

## `handle_request(self, message)`

Decode a message and forward command to robot.

**Parameters:**
- message (str): The message to be decoded.

**Returns:** (str) Success or error message.

## `if __name__ == "__main__"`

Code that is run on startup of the program. Initializes own IP address with localhost and port to listen on with 8001.