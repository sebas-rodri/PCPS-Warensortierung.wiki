![handleRequest_robot](uploads/2057da0d709444216f099a81f563590d/handleRequest_robot.png)

### Functions:

[[_TOC_]]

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

## `if __name__ == "__main__"`

Code that is run on startup of the program. Initializes own IP address with localhost and port to listen on with 8001.