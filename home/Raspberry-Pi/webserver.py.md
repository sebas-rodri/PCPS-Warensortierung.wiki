Receives and sends messages from and to the raspi-backend docker and prints them on the website accordingly.

[[_TOC_]]

# Functions:

## `index()`:

Renders a website.

**Returns:** The rendered website.

## `handle_connect()`:

Placeholder for implementation of further features on connection with client.

## `handle_get_counter_value()`:

Saving values of counters of current session.

## `handle_get_threshold()`:

Saving threshold of current session.

## `handle_get_if_full()`:

Saving status of boxes of current session.

## `handle_disconnect()`:

Placeholder for implementation of further features on disconnection with client.

## `increment(box)`:

Increment the counter of packages in the specified box.

**Parameters:**
- `box` (str): ID of box.

## `box1full()`:

Set box 1 to full.

## `box2full()`:

Set box 2 to full.

## `box1empty()`:

Set box 1 to empty.

## `box2empty()`:

Set box 2 to empty.

## `handle_start_pause()`:

Start or pause the active session respectively. Send fitting message to raspi-backend.

## `update_threshold(data)`:

Set a new threshold. Send fitting message to raspi-backend.

**Parameters:**
- `data` (int): Value of threshold in gram.

## `handle_request(message)`:

Decode and handle incoming commands.

**Parameters:**
- `message` (str): Message to be decoded.

**Returns:** (str) Success or error message.

## `start_server(self)`:

Open a server and start listening.

## `if __name__ == "__main__"`

Code that is run on startup of the program.