# Task List
## THEMICHAELHU
* Timer will stop and reset when player sends number and start when it is the player's turn. Upon reaching 0, stop and reset and send a random number
* Include last 5 number sent in message from server, send that to client to display
* Show bingos with raphael.js, have list of bingos for each board (row 4, diag 2, etc)
* Move room code generation logic from controller to model
* Change room name from show page
* Instructions modal in lobby
* __Make it pretteh__

### Nice to have
* Come up with better name than vsaBingo
* Move join page to a modal
* Funny error pages/easter eggs

## MIRDATHEBIRDA
* look at pages mike sent
* look at bingo card generator 
* Once rendering the board from server messages is done, set bingo page to say "Waiting for other players..." before the first update message is received
* draw the board based off message -- get message in js and pass to ruby and use ruby to draw bingo squares 
there's an or......... give ids to all the bingo squares ....... then use js to set the text of each bingo square that way =-= use jquery to find the elemnt by its id and set a number to it........ lets just say: :+1:
* draw squares using html :+1:
* table - rows and squares :+1:
* look at examples :+1:
* dont blatantly copy :+1:
* color changing thingss --hover and click color -- messssage servvvvvvvvvvvvvvvvvvvvvers :+1:
* timer ish done too c: :+1: 


# General Bingo Game Flow
* show "waiting for other players..." until you get update with board info
* parse board from `["players"][player_id]["board"]` in update message and render it (it will be a 2d array)(need to add number called so we can show that also, keep an array of previous numbers called on the frontend (or keep the list in the server so we can also check if a number's already been called))
* check if `player_id == ["turn"]` in update message, if so, highlight the first bingo square they click and send that to the server (and somehow stop subsequent clicks from registering by maybe setting a variable to `["turn"]` and nulling it out after a click)(or maybe add `player_id` to the number message and check on the server and add players to the game_over message) If the timer runs out, client code should randomly choose a number.
* repeat previous two steps until a game_over message is received. Display a winner: `["message"]` in a modal that pops up and let the victor type a victory message
* display the victory_msg message when it's received and maybe have a "back to lobby" button