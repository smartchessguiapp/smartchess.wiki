# <a name="top"></a>Board controls

[Move input](#move-input)

[Flip board](#flip-board)

[Reset](#reset)

[To begin](#to-begin)

[Back](#back)

[Forward](#forward)

[To end](#to-end)

[Delete](#delete)

[Start engine](#start-engine)

[Stop](#stop)

[Make analyzed move](#make-analyzed-move)

[Train panel](#train-panel)

[Add to training positions](#add-to-training-positions)

[Delete from training positions](#delete-from-training-positions)

[Back to last training position](#back-to-last-training-position)

[Random training position](#random-training-position)

[Anchor](#anchor)

[Jump to anchor](#jump-to-anchor)

[Hint](#hint)

# Move input
[top](#top)

You can use drag and drop style manual move input. Clicking on the right side of the board takes you one move forward in the game. Clicking on the left side takes you one move back. To disable click navigation use : [Settings - Profile - Disable board click navigation](Settings-menu#profile) .
# Flip board
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/flip.png)

Flips the board.
							
# Reset
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/resett.png)

Resets the game to the starting position of the variant ( or a random starting position 
in the case of Chess960 ). All move information will be lost.
							
# To begin
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/begint.png)

Jumps to the beginning of the game.
							
# Back
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/backt.png)

Goes back one move. The move won't be deleted.
							
# Forward
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/forwardt.png)

Goes forward one move ( in the main variation ).
							
# To end
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/endt.png)

Jumps to the end of the game.
							
# Delete
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/delt.png)

Deletes the current move. All lines following this move will be deleted as well.
							
# Start engine
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/startt.png)

Starts the engine(s).
							
# Stop
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/stopt.png)

Stops the engine(s).
							
# Make analyzed move
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/maket.png)
Make the current best move of the highest ranked running engine. See also: [Engines tab - Engine rank](Engines-tab#engine-rank) .
# Train panel
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/trainpanel.PNG)
Selects training mode. To exit training uncheck the checkboxes or click on anywhere else on the train panel. Checking "Train" mode will let you play against the book. Antichess solution moves will be looked up. Checking "Build" mode will let you build a known mate tree. This means that the machine will try all moves of the mated side against you. If there is no book move for themating side, it searches for one and shows it to you for the first time. For the next time itwill be hidden. You can always look it up by switching to the "Book" tab. If both "Train" and "Build"are checked, you can play against the machine. The extent to which the machine makes optimal moves can be set in "Settings - Eval - Play move factor" and "Settings - Eval - Play move limit".See also : [Settings - Eval](Settings-menu#eval) .
# Add to training positions
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/addto.png)

Adds position to training positions.
							
# Delete from training positions
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/remove.png)

Deletes position from training positions.
							
# Back to last training position
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/goback.png)

Goes back to the latest training position.
							
# Random training position
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/roulette.png)

Sets up a random training position.
							
# Anchor
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/anchor.png)

Creates an anchor to the current game position.
							
# Jump to anchor
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/favourite.png)

Jumps to anchor position.
							
# Hint
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/hint.png)

Suggest an engine move, makes it on the board and stores it in the book.
							