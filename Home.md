# Task List
## THEMICHAELHU
* Make message bigger
* hover color on mobile should be red
* Add names to show page
* fix restart bug
* show name of winner
* resend join if no update
* Investigate connection timeout (pong messages) https://github.com/websocket-rails/websocket-rails/blob/master/lib/assets/javascripts/websocket_rails/websocket_rails.js.coffee#L139-L141
* add Haymaker font for the prettiness
* Move js to the coffee files http://theflyingdeveloper.com/controller-specific-assets-with-rails-4/ , make dispatcher `window.dispatcher`
* Show bingos with raphael.js, have list of bingos for each board (row 4, diag 2, etc)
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