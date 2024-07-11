Manages SQLite database operations.

[[_TOC_]]

# Functions:

## `__init__(self, db_name)`

Initializes the DatabaseManager instance with a SQLite database connection.

**Parameters:**

- `db_name` (str): The name of the SQLite database file.

## `createTables(self)`

Creates following tables:

- packets: packets that are currently in a box, before emptying.
- archive: history of all packets being sorted since system setup.

## `set(self, weight, box_id)`

Inserts data into the 'packets' table and the 'archive' table.

**Parameters:**

- `weight` (int): The weight value to insert.
- `box_id` (int): The box ID to associate with the weight.

## `getById(self, packet_id)`

Fetches one packet by ID.

**Parameters:**

- `packet_id` (int): The ID of the packet to fetch.

**Returns:** (int) Row in the table 'packets' 


## `getAll(self, table_name)`

Fetches and prints all data from the specified table.

**Parameters:**

- `table_name` (str): The name of the table from which to fetch data.

## `getPacketsInBox(self, box_id)`

Fetches and prints all packets currently in a specific box.

**Parameters:**

- `box_id` (int): The ID of the box.

## `getPacketsInBoxCount(self, box_id)`

Fetches the count of packets currently in a specific box.

**Parameters:**

- `box_id` (int): The ID of the box.

**Returns:** (int) The count of packets currently in the box.

## `emptyBox(self, box_id)`

Deletes all packets from a specific box in the 'packets' table.

**Parameters:**

- `box_id` (int): The ID of the box to empty.

## `close(self)`

Closes the database connection.

## `emptyAndClose(self)`

Empties all boxes and closes the database connection.

## `if __name__ == "__main__"`

Code that is run on startup of the program.