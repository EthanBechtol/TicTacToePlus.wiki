# Timer Manager Methods
#### `start_timer` (player_character: str)
- `player_character`: the character representation of a given character (i.e. 'x' or 'o').

Starts the timer for the given player.
***
#### `end_timer` (player_character: str)
- `player_character`: the character representation of a given character (i.e. 'x' or 'o').

Ends the timer for the given player and adds the elapsed time to their overall timer.
***
#### `get_time` (player_character: str)
- `player_character`: the character representation of a given character (i.e. 'x' or 'o').

Returns the total time elapsed (in seconds) for the given player.
***
#### `get_timers` (no arguments)

Returns a dictionary containing the player (key) as well as the total time elapsed (in seconds) for the given player (value).