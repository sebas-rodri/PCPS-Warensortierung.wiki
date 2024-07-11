This file declares an object "Session" with following variables and functions:

[[_TOC_]]

# Variables:

| Name | Type | Default Initialization | Description |
|------|------|------------------------|-------------|
| `host` | str | 'localhost' | local IP address |
| `port` | int | 5001 | local port to listen on |
| `active` | bool | False | is session active |
| `box1Full` | bool | False | is box 1 full |
| `box2Full` | bool | False | is box 2 full |
| `box1` | int | 0 | number of packages in first box |
| `box2` | int | 0 | number of packages in second box |
| `threshold` | int | 100 | threshold to sort by |

# Functions:

## `__init__(self)`

Initializes a new Session object.

## `start_pause(self)`

Starts or pauses current session.

## `increment_box1(self)`

Increments the number of packages in first box.

## `increment_box2(self)`

Increments the number of packages in second box.

## `send_message(self, message, host, port)`

Sends a message.

**Parameters:**

* `message` (str): The message to send.
* `host` (str): The IP address of the intended recipient.
* `port` (int): Port the intended recipient is listening on.

**Returns:** (str) Response of the recipient.