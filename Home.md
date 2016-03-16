# Task List
## THEMICHAELHU
* Make a Dev branch
* Move room code generation logic from controller to model
* Keep list of previously called numbers on server
* Check the number message from client for a `player_id` and that the number hasn't already been called
* Make game_over message look like update message, but with `["turn"]` set to `null` and with a victor
* If a player leaves, recalculate turns after dropping that player's info
* If a player tries to join after the game starts, they should not get the start message from the server, instead, they should get some sort of error message
* After the game ends, clear the `room_id` of any player associated to the room and delete the room.
* Clear out players that haven't been updated in a day. If a session has a player, skip the name entry or prepopulate the form field and update the user.

### Nice to have
* Come up with better name than vsaBingo
* Style views, add a common layout
* Move join page to a modal
* Funny error pages/easter eggs

## MIRDATHEBIRDA
* look at pages mike sent
* look at bingo card generator 
* Once rendering the board from server messages is done, set bingo page to say "Waiting for other players..." before the first update message is received
* draw the board based off message -- get message in js and pass to ruby and use ruby to draw bingo squares 
there's an or......... give ids to all the bingo squares ....... then use js to set the text of each bingo square that way =-= use jquery to find the elemnt by its id and set a number to it

###mirdathebirdafinsihedohhappydays ;w;
* draw squares using html
* table - rows and squares
* look at examples
* dont blatantly copy
* color changing thingss --hover and click color -- messssage servvvvvvvvvvvvvvvvvvvvvers
* timer ish done too c: :+1: 


# General Bingo Game Flow
* show "waiting for other players..." until you get update with board info
* parse board from `["players"][player_id]["board"]` in update message and render it (it will be a 2d array)(need to add number called so we can show that also, keep an array of previous numbers called on the frontend (or keep the list in the server so we can also check if a number's already been called))
* check if `player_id == ["turn"]` in update message, if so, highlight the first bingo square they click and send that to the server (and somehow stop subsequent clicks from registering by maybe setting a variable to `["turn"]` and nulling it out after a click)(or maybe add `player_id` to the number message and check on the server and add players to the game_over message) If the timer runs out, client code should randomly choose a number.
* repeat previous two steps until a game_over message is received. Display a winner: `["message"]` in a modal that pops up and let the victor type a victory message
* display the victory_msg message when it's received and maybe have a "back to lobby" button