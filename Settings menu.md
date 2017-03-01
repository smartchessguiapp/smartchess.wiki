# <a name="top"></a>Settings menu

[Eval](#eval)

[Book](#book)

[Board](#board)

[Profile](#profile)

[Reset all](#reset-all)

# Eval
[top](#top)


<b>Depth</b> sets the shallow search depth of the engine.
							

<b>Bonus</b> sets the bonus that is added to depth when performing a deep search.
							

<b>Color moves by score</b> when checked move evaluation by the engine or minimax will
annotate the move with the color coded annotation.
							

<b>Minimax depth</b> is the depth to which minimax should be performed.
							

<b>Play move factor</b> determines the bias toward the best move when in Train-Build mode.
100 means always the best move is played, 0 means all moves are played with equal chance.
							

<b>Play move limit</b> - moves valued less then this will not be played in Train-Build mode.
							

<b>Hint factor</b> determines the bias toward the best move giving a hint.
100 means always the best move is played, 0 means all moves are played with equal chance.
							

<b>Hint limit</b> - moves valued less then this will not be hinted.
							

<b>Search factor</b> determines the bias toward the best move when auto building book ( search ).
100 means always the best move is selected, 0 means all moves are selected with equal chance.
							

<b>Search depth bonus</b> is always added to search factor when going to the next depth.
							

<b>Minimax after</b> determines after adding how many nodes minimax will take place.
							

<b>Create minimax log</b> creates a log when checked.
							

<b>Use eval timeout</b> when checked eval timeout is applied.
							

<b>Eval timeout</b> when applied means that if going to the next depth at any depth requires 
more time than this, the evaluation of the move will be finished.
							
# Book
[top](#top)


<b>Auto add move</b> when checked adds every move made on the board to the book.
							

<b>Auto inc plays</b> when checked increases play count for every move made on the board.
							

<b>Antichess dir</b> selects the directory which contains the Antichess solution.
							

<b>Max book depth</b> is the max depth to which games are added to the book.
							

<b>Check replica</b> if checked prevents a game already added to the book to be added again.
							

<b>Hide result stats</b> if checked hides result statistics.
							

<b>Show met by move</b> if checked shows the best response to a given move.
							
# Board
[top](#top)


Board settings lets you control the piece size, chess font, piece and square color, material, opacity
and the relative size of pieces compared to a square ( piece factor ). For changes to take effect press
the "Apply changes" button. When applying changes the GUI will be restarted. Upon restart
some of the GUI's state, like that of the game browsers', may be forgotten 
( the current game however is always remembered ).
							
# Profile
[top](#top)


<b>My handle</b> lets you specify a handle ( or name ) which if appears in the PGN as player black
or player white the board will be flipped accordingly upon opening the PGN. This handle can also 
be used for PGN filtering purposes.
							

<b>Auto select PGN tab</b> when checked will auto switch to the PGN tab whenever a PGN is opened.
							

<b>PGN list page size</b> spcecifies how many games will be shown in the PGN list per page.
							

<b>Disable board click navigation</b> if checked disables back and forward navigation by
clicking on the left and right side of the board.
							

<b>Ok</b> for changes to take effect and close the window press Ok.
							
# Reset all
[top](#top)


Resets all settings. All settings information will be lost, apply with care.
							