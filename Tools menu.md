# <a name="top"></a>Tools menu

[Sync lichess book](#sync-lichess-book)

[Rating charts](#rating-charts)

[Show auxiliary books](#show-auxiliary-books)

[Close auxiliary books](#close-auxiliary-books)

[Add PGN games to book](#add-pgn-games-to-book)

[Filter PGN](#filter-pgn)

[Setup board manually](#setup-board-manually)

[Browse all games](#browse-all-games)

[Add all games to PGN list](#add-all-games-to-pgn-list)

[Delete current book](#delete-current-book)

# Sync lichess book
[top](#top)


If you have synchronized a lichess PGN, then you can use this tool to create a white and a black book from it.
The games will be filtered using the Filter PGN settings.
The generated books will be called [handle]_white and [handle]_black, where handle is the lichess handle set in Profile.
							
# Rating charts
[top](#top)


Compiles rating histories and draws candlestick charts using a bulk PGN
containing a player's games.
The games in the PGN are supposed to be ordered by date, particulary the 
most recent game should come first.
							

<b>PGN file</b> lets you select the absolute path of the bulk PGN.
							

<b>Create charts</b> lets you create the charts. This operation may take time
if the PGN file is large. You can abort this operation.
							

<b>Rating category combo</b> is created based on the rating categories ( which can be
variants or time controls ) and is sorted according to the number of games in each category.
							

<b>Number of playing days combo</b> lets you select how many of the latest playing days is
presented in the chart. Setting it to ALL will include all playing days.
							
# Show auxiliary books
[top](#top)


In addition to the currently selected book shown in the Book tab, show additional books
in separate windows. Auxiliary books are view only, the usual editing operations don't 
work for them.
							
# Close auxiliary books
[top](#top)


Closes any open auxiliary book.
							
# Add PGN games to book
[top](#top)


Adds all games that are listed in PGN games tab to the book.
							
# Filter PGN
[top](#top)


Filters a PGN files based on various criteria. A mutliple game PGN will be created 
containing only those games that satisfy the filtering conditions.
							

<b>Inpute file name</b> specifies the multiple game PGN that is to be filtered.
							

<b>Output file name</b> specifies the name of the file the will be created. This file
will always be located in the "stuff/[Current Variant]/filtered" directory. It will have
an ".xml" extension which is added automatically, so you only need to type in the name.
							

<b>Player white</b> if specified searches for games with that white player.
							

<b>Player black</b> if specified searches for games with that black player.
							

<b>Search</b> performs the search.
							

<b>Handle white</b> will set up a search in which player white is the handle set in Settings - Profile.
							

<b>Handle black</b> will set up a search in which player black is the handle set in Settings - Profile.
							

<b>Ignore won</b> ignores games won by handle.
							

<b>Ignore lost</b> ignores games lost by handle.
							

<b>Ignore draw</b> ignores games drawn by handle.
							

<b></b>
							

<b>For all</b> if set the above ignore conditions apply to all games. In this case "won" refers to
result "1-0" ( white won ), lost to result "0-1" ( black won ) irrespective of who played the game.
							

<b>Rating</b> is the minimum average rating of the game.
							

<b>Max games</b> sets a limit to maximally how many games the filtered file may contain.
							

<b>Min plies</b> requires the game to have at least that many plies
( useful for ignoring aborted games for example ).
							

<b>Min time</b> refers to the minimum time control of the game is seconds ( increment is ignored ).
							

<b>Max time</b> refers to the maximum time control of the game is seconds ( increment is ignored ).
							

<b>Date from</b> specifies the starting date.
							

<b>Date to</b> specifies the finishing date.
							
# Setup board manually
[top](#top)


Set up the board position manually. All move information will be lost.
							
# Browse all games
[top](#top)


List in the PGN games tab all the games that has ever been opened by the program
in the current variant.
							
# Add all games to PGN list
[top](#top)


Add all games listed in the PGN games tab to the currently open PGN list.
							
# Delete current book
[top](#top)


Deletes the current book. This operation cannot be undone, so be careful.
							