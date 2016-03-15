# Message Documentation
## Server sent
### Room
* __update__: _{type: "update", count: player count, players: hash of `player_id` to `{}`}_, used to update the players currently in the room
* __start__: _{type: "start"}_, fired when a player in the room presses the start button

### Bingo
* __update__: _{type: "update", turn: player whose turn it is, players: hash of `player_id` to {name, board, next player}}_, used to update the players with their board, other players' names, the turn
* __game_over__: _{type: "game_over", victor: winner's `player_id`, players: hash of `player_id` to {name, board, next player}}_, sent when a winner has been chosen
* __victory_msg__: _{type: "victory_msg", message: the message}_, the winner's message

## Client sent
### Room
* __join__: _{type: "join", player: `player_id`, room: `room_id`}_, fired when player joins the room
* __leave__: _{type: "leave", player: `player_id`, room: `room_id`}_, fired when player leaves the room
* __start__: _{type: "start", player: `player_id`, room: `room_id`}_, fired when any player clicks the start button

### Bingo
* __join__: _{type: "join", player: `player_id`, room: `room_id`}_, fired when player joins the room
* __leave__: _{type: "leave", player: `player_id`, room: `room_id`}_, fired when player leaves the room
* __number__: _{type: "number", player: `player_id`, room: `room_id`, message: number}_, contains the number the player chooses to call
* __victory_msg__: _{type: "victory_msg", player: `player_id`, room: `room_id`, message: victory message}_, a blurb sent by the winner of the game to put the other player's in their place/kick them while they're down