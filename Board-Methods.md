# Board Class Methods
#### `get_board` (no arguments)
Returns a 2d tile array contaning the current board state.
***
#### `print_board`(show_coordinates=True, underlining=True)
- `show_coordinates`: optional argument that enables coordinate numbers on the top/left of the game board.
- `underlining`: optional argument that determines whether or not underlining will be used. Some systems may not support the method used thus resulting in unreadable text.

Prints the board to the console in text.
***
#### `print_endscreen`(timer_data: TimerManager)
- `timer_data`: an argument that allows individual player timer data to be printed on the end screen.

Prints an end screen for the game that contains: moves made and how long players spent making their moves.
***
#### `set_tile`(row: int, column: int, character: str)
- `row / column`: specifies the space in which to edit the tile.
- `character`: the character to place in the tile (i.e. 'x' or 'o').

Sets the tile at the given coordinates to the given character. If the tile is already occupied, throws an OccupiedSpaceError exception.
***
#### `check_capacity`(verify=False)
- `verify`: if set to true, forces the method to check each individual tile to see if it is empty or not.

Returns the number of spaces left on the board. Without `verify`, the method relies on a separate variable incremented when a player makes a move to calculate the number of spaces remaining (more efficient).
***
#### `reset`(no arguments)
Resets the board and any additional statistics.
***
#### `check_any_win` `check_win_horizonal` `check_win_vertical` `check_win_slant_right` `check_win_slant_left` (row: int, column: int)
Checks whether or not a character has satisfied a win condition by spanning across the board in a given direction (horizontally, vertically, or diagonally). Uses a given coordinate position to infer the character it is checking for and evaluates that row/column/diagonal accordingly. `check_any_win` checks all win cases.
