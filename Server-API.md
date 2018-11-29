# Server API

All communication between the client and server is done in JSON. Since we're using low-level TCP and reading line by line, make sure the JSON doesn't have any newlines in it.

**NOTE:** In the code examples, all strings are verbatim unless there's brackets around it, e.g. `[string]`, in which case it's a variable (and don't put the brackets in the JSON).

## Client to Server API
All JSON will be formatted as `{"command": "[command_type]", "data": {}}`, where `data` is an object with different fields depending on the `command_type` specified. In addition to the return values listed below, all events can return a message with a `event` of [`error`](#error).

Clients may add more fields to `data` if desired, these will be ignored normally but could be useful for debugging, as they will be sent in any [`error`](#error) response.

### Command Types

#### `register_user`
Data fields:
* `username`: Desired username of the player
 
Return events: [`user_registered`](#user_registered)

#### `get_game_list`
Data fields: None  
Note: You still need to send a `data` object in the JSON, just make it an empty string

Return events: [`game_list`](#game_list)

#### `join_game`
Data fields: 
* `color`: Desired color of the player, must be `yellow`, `blue`, `red`, or `green`
* `name`: name of the game to join

Return events: [`game_data`](#game_data), [`player_joined`](#player_joined)

#### `create_game`
Data fields:
* `name`: Name of the game to create
* `color`: Desired color of the player, must be `yellow`, `blue`, `red`, or `green`
  
Return events: [`game_data`](#game_data), [`player_joined`](#player_joined)

#### `get_game_data`
Data fields:
* `name`: Name of the game to retrieve data for

Return events: [`game_data`](#game-data)

#### `update_pawn`
Data fields:
* `game`: Name of game to update
* `pawn`: Pawn to update
* `new_position`: Position to update to
* `turn_ends`: Boolean indicating whether to move to the next player or not. 

Return events: [`pawn_updated`](#pawn_updated), [`next_turn`](#next_turn)

If there's more than one pawn movement in a turn (i.e. a Sorry! card is played), send each movement separately, and set `turn_ends` to `false` for the first one(s), then set it to `true` for the last one.

#### `start_game`
Starts a game

Data fields:
* `game`: Game to start

Return values: [`game_started`](#game_started), [`next_turn`](#next_turn)

## Server to Client API
All JSON from the server will be in the format `{"event": "[event_type]", data: {}}` where `event` is one of the below types and `data` is an object with the fields specified per type below

### Event types

#### `user_registered`
Sent as a response to [`register_user`](#register_user).

Data fields:
* `username`: Username that was registered

#### `game_list`
Sent as a response to [`get_game_list`](#get_game_list).

Data fields:
* `games`: List of available game objects, where `game_name` is the name of the game, `players` is a object with a list of usernames and what color they are

Example:
```json
"data": {
  "[game_name]": {
    "players": {
      "[username1]": "[blue]",
      "[username2]": "[red]",
    }
  }
}
```


#### `player_joined`
Sent when a player joins a game the user is in

Data fields:
* `game`: Name of the game
* `name`: Username of the joining player
* `color`: Color of the joining player

#### `player_left`
Sent when a player leaves a game the user is in (currently only when the player's connection closes)

Data fields:
* `game`: Name of the game
* `name`: Username of the player leaving

#### `game_data`
Sent to a user when they first join the game, and to all users when a new user joins to update the board state.

Data fields:
* `game`: Name of the game
* `players`: List of player usernames and their colors
* `turns`: List of which players have the next turns, in order (so the first user is currently taking their turn, the second user is next up, etc.)
* `board`: State of the game board when they enter, where the key is "[color initial][pawn number]" and the value is the position on the board.

Example:
```json
"data" {
  "players": {
    "[username1]": "[blue]",
    "[username2]": "[red]",
  },
  "turns": ["[username1]", "[username2]"],
  "board": {
    "[B1]": "[B22]",
    "[B2]": "[B22]",
    "[B3]": "[B22]",
    "[B4]": "[B22]",
    "[R1]": "[R22]",
    "[R2]": "[R22]",
    "[R3]": "[R22]",
    "[R4]": "[R22]",
  }
}
```

#### `pawn_updated`
Sent when a pawn is moved from [`update_pawn`](#update_pawn)

Data fields:
* `game`: Name of the game
* `player`: Player that did the moving
* `pawn`: Pawn that was updated
* `new_position`: New position on the board

#### `next_turn`
Sent to indicate the current player's turn is over and the next player's turn starts

Data fields:
* `game`: Name of the game
* `player`: Player whose turn it now is.

#### `game_started`
Sent when someone starts the game or 4 players join

Data fields:
* `game`: Name of game that is starting

#### `error`
Sent as a response to any [client command](#client-to-server-api) that fails for some reason

Data fields:
* `text`: Description of the error
* `original_message`: Copy of the JSON that was sent. This will usually be a JSON object, unless the failure is invalid JSON, in which case it will be returned as a string.