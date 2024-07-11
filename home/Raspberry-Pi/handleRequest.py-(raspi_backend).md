Receives and forwards messages received from the Arduino.

[[_TOC_]]

Outline of the procedure:
![handleRequest_backend](uploads/e40d2bc347054c467a9f4c3c6caaa3b0/handleRequest_backend.png)

# Functions

## `__init__(self, host='localhost', port=8000)`

Initialize own IP as host, the port to listen on and the database.

**Parameters:**
- `host` (str): Own IP address, initialized as localhost.
- `port` (int): Port to listen on, initialized as port 8000

## `start_server(self)`

Open a server and start listening.

## `send_message(self, message, host, port)`

Send a message.

**Parameters:**
- `message` (str): The message to send.
- `host` (str): The IP address of the intended recipient.
- `port` (int): Port the intended recipient is listening on.

## `handle_request(self, message)`

Decode a message, log the info gained in the database and forward the command accordingly.

**Parameters:**
- message (str): The message to be decoded.

**Returns:** (str) Success or error message.

## `if __name__ == "__main__"`

Code that is run on startup of the program.