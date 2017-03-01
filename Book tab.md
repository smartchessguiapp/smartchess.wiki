# <a name="top"></a>Book tab

[Paste PGN button](#paste-pgn-button)

[Book combo](#book-combo)

[Add book button](#add-book-button)

[Save book button](#save-book-button)

[Look up solution button](#look-up-solution-button)

[Look up solution tree button](#look-up-solution-tree-button)

[Add move to book](#add-move-to-book)

[Annotate move buttons](#annotate-move-buttons)

[Delete all moves button](#delete-all-moves-button)

[Search button](#search-button)

[Book board control buttons](#book-board-control-buttons)

[Book store analyzed move button](#book-store-analyzed-move-button)

[Add one deep move button](#add-one-deep-move-button)

[Add six shallow moves button](#add-six-shallow-moves-button)

[Eval this button](#eval-this-button)

[Reeval one and three buttons](#reeval-one-and-three-buttons)

[Eval all button](#eval-all-button)

[Minimax button](#minimax-button)

[Remove button](#remove-button)

[Book moves](#book-moves)

# Paste PGN button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/paste.png)
Sets up the game from the PGN on the clipboard. See also : [Open PGN](File-menu#open-pgn) .
# Book combo
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/bookcombo.PNG)

Select current book.
							
# Add book button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/add.png)

Creates a new book and adds it to the book combo. The newly created book becomes the 
current one.
							
# Save book button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/savet.png)

Save the book to disk. Normally the book is only saved when switching to an other book or 
closing the program. Next to the Book "Save" button normally the number of positions in the 
book is shown. Upon saving book positions with no moves will be deleted. Right after saving 
instead of the number of positions the file size of the book will be shown here.
							
# Look up solution button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/lookupsolution.PNG)
Looks up the Antichess solution for the given position. For white the move will be annotated "!" for black the moves will be annoted "!?". To select the directory which contains the long  lines of Antichess solution. See also : [Settings - Book](Settings-menu#book) .
# Look up solution tree button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/lookupsolutiontree.PNG)

Looks up the Antichess solution tree for the given position. This means the all lines starting
from the given position present in the solution will become part of the book. Don't use this 
if the solution tree is very large ( when the position is close to the starting position ).
							
# Add move to book
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/addto.png)

Adds the current move to the book without annotation. The game will go back to the position 
in which the move was made and the book page of that position will be shown with this move 
added.
							
# Annotate move buttons
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/annotmovebuttons.PNG)

These buttons annotate the current move and don't go back to the previos position.
							
# Delete all moves button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/caution.png)

Deletes all moves from the book belonging to this position. Use it with care.
							
# Search button
[top](#top)

Starts automatic book building from the given position. See also : [Settings - Eval](Settings-menu#eval) .
# Book board control buttons
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/bookboardcontrol.PNG)
These buttons behave the same way as the control buttons under the board ( see also :  [Board controls](Board-controls#)  ) except that the make analyzed move button also stores the move with its evaluation in the book.
# Book store analyzed move button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/src/main/resources/icons/goback.png)

This button stores the current best move of the engine, and stops the engine. The move 
will be shown among the book moves.
							
# Add one deep move button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/addonedeep.PNG)
Adds to the existing book the move considered best by the engine apart from the existing ones. The depth is Eval depth + Bonus depth. See also : [Settings - Eval](Settings-menu#eval) .
# Add six shallow moves button
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/addsixshallow.PNG)
Adds to the existing book six moves considered best by the engine apart from the existing ones. The depth is Eval depth. See also :  [Settings - Eval](Settings-menu#eval) .
# Eval this button
[top](#top)

Evaluates the current move with the engine. The depth is Eval depth + Bonus.See also :  [Settings - Eval](Settings-menu#eval) .
# Reeval one and three buttons
[top](#top)

![alt tag](https://raw.githubusercontent.com/smartchessguiapp/smartchess/master/web/reevalbuttons.PNG)
Reevaluate one or three moves respectively at Eval depth + Bonus depth.Always the top move(s) in the book are reevaluated. See also : [Settings - Eval](Settings-menu#eval) .
# Eval all button
[top](#top)

Evaluates all the moves in the current position at Eval depth. Before evaluation all moves will be deleted.See also : [Settings - Eval](Settings-menu#eval) .
# Minimax button
[top](#top)

Minimaxes the book to the current position.See also : [Settings - Eval](Settings-menu#eval) .
# Remove button
[top](#top)

Removes all the positions from the book that a minimax operation would reach.That is the subtree to minimax depth. See also : [Settings - Eval](Settings-menu#eval) .
# Book moves
[top](#top)

Below the book control panel the book moves belonging to the position are shown.You can annotate, delete and comment each move separately. To annotate click on the annotation marks. To delete click on the X. To comment click on the comment. Antichess solution moves appear with the comment "solution" and with a different background color.You can also set a priority value to moves from 0 to 10. Increase this with "up" and decrease it with "dn" or set it directly by clicking on the priority value. Priorities from 1 to 5 will remain in their place but marked. Priorities 6 to 10 will enjoy precedence above other move sorting criteria and will jump to the top. You can auto add moves made on the board and auto increase the number of plays for the given move. See also : [Settings - Book](Settings-menu#book)  - Auto add move and Inc. plays checkboxes.