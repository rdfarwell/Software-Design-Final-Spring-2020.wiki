# Problem Statement
Our task is to make a multiplayer fantasy sports/fantasy TV game. The game should feature at least 4 main features: 
1. Persistent log/database (SQL, csv, txt)
2. Draft for each player to select their team
3. Trades for players to execute throughout the season
4. Scoring for each team throughout the season
5. Any additional features

*For our game, we elected to make a fantasy Overwatch, based on the popular team-based multiplayer game from Blizzard Entertainment of the same name.

# User Documentation
The game runs through two Java files ``RunServer`` and ``RunClient``. First, you must run ``RunServer``, then if on 1 machine, enable parallel-run for ``RunClient``, and run 4 instances of ``RunClient``. Once all 4 clients (players) are connected the game will signal this to all players and the server. For users, the server is not editable and serves as a log for the game. 

Players should use the Client GUI "Fantasy Overwatch" to play the game. The Client GUI features 3 elements. The top element is a scrollable text area that shows all messages from the server and other players. On the bottom is a text field for entering messages/commands, and to the right a "send" button to send the typed message/command (which can also be activated by pressing the "enter" key). 

Once the client is running, players can type anything in the text area to send a message to all players, or can type @help to get a list of all available commands. The list of all available commands is: 
~~~
@turn - sends a message to all players whose turn it currently is
@team [playerNumber] - Lists the team associated with playerNumber (leaving playerNumber blank returns your team)
@score - Lists each player, their win total, and overall score
@character - Lists all characters in the game
@open - Lists all characters that are open to be drafted
@stats [character] - Gives the stats of the corresponding character
@draft [character] - drafts the character you entered to your team
@draft auto - automatically picks a character for you
@replace [character to replace, replacement character] - replaces a character on your team with another character
@trade [playerNumber, your character offer, character you want] - sends playerNumber a message stating you want to trade said characters
@trade accept - accepts the trade you were sent
@trade deny - denies the trade you were sent
@player [playerNumber] - sends a message to player associated with playerNumber
@ready - tells the server that you are ready for the current weeks competition to run
~~~
To start once all players are connected, the first player will draft a player by either typing "@draft [character]" or by typing "@draft auto" to select a specific character or get a random character respectively. To make the drafting more fair, the draft works by calling players 1-4, then player 4 again, down to player 1 who goes twice, back up to player 4 who goes twice, and so on until the 1st player has the last pick. Each team gets to draft six players, out of 32 total characters, which leaves 8 undrafted characters.

Once the draft is over, players can elect to trade or replace players on their team if they wish by calling the respective commands as shown above. Furthermore, to continue into the season of 6 weeks, all players must first type @ready to ready up. For each week in the season, all players must type @ready to begin the next week. At the end of every week, a summary of scoring is given to every player, along with a message stating whether or not they won the week. During any week in the season, players can execute trades or replacements if they do not like the performance of their team. 

# Developer Documentation

The backbone of this project is our ``Server`` and ``Client`` classes. These contain most of the necessary code to make Fantasy Overwatch work. ``Client`` controls the GUI for the Users and handles the inputs and outputs from the server to convey meaningful information to the User. ``Server`` Contains most of the fantasy game's logic. ``Server`` features an executor service that runs four objects called Player, each in their own thread. Each Player has a ``Team`` associated with them that stores their characters and stats corresponding to the season. Furthermore, the Player object contains a ``run`` method which controls the game, and execution of each Player thread. Each component of run, and all features of the fantasy draft game, are explained in sections below.

## Database

``DataBase`` controls the .csv file that contains each character used in drafting. It also contains various methods that can pull necessary information by searching, such as listing character names and stats of a specific character. ``Database`` stores the contents of the .csv file in a matrix.

## Drafting

Drafting is done by having a user send a message from their client using @draft followed by the name of character. ``Draft`` contains methods that can validate the user's draft choice as legitimate. ``draftable`` makes sure that the character the user wants to draft hasn't already been drafted. ``validName`` checks that the name entered is a valid character. ``auto`` is an auto drafter that automatically drafts a character for the player that calls the command for that round. ``updateCurrentPlayer`` is called after each player drafts a character, setting current player to the next player in the predetermined draft order, so the draft is in a fair order.

## Trading

``Trade`` is an object that is created when a trade is initiated, and deemed valid, by a player. The ``Trade`` object handles the the player that sent the trade, the player that is being offered a trade, and the two characters in question. The player that receives a trade offer will have the ability to accept or deny the trade by sending the corresponding response from their client.

An important component of trading is chatting. Users are able to send a global message by typing something in the text box and sending it. However, if a player would like to send a private message, this is handled by the *@player(player number)* command. For example, *@player2* followed by a message, would send a message to player 2 consisting of the message entered after *@player2*.

## Scoring

The scoring season consists of 6 weeks, each of which begins by having every player ready up using the *@ready* command. Each week, two players face off. Each character uses their stats and some random numbers, to mimic chance, to determine their weekly score for that week. This is handled by ``Score`` which contains the method that mimics a match between two players and tracking the current week of the season. Between the two players, the player with the highest weekly score wins that week, and each weekly win is counted towards their final score. Ultimately, the final winner is decided by the number of wins they had throughout the season. In the case of a tie, the player with the higher total score will be granted the higher placement. At any time, the *@score* command can be used to get the wins and total score of each player. The next week will not start until all players state they are ready again.

## Extra Features

Below are features we believe are beyond what the problem statement.

#### Auto Draft

A user can enter *@draft auto* such that the character with the highest total stats will be added to their teams roster. This is done within ``DataBase.auto()``.

#### Team Tracking

A user can enter *@team [playerNumber]* as a means of seeing the members of a specific player's team.

#### Replacements

The user is able to use the *@replace(character to replace, replacement character)* command to replace a member of their team with a character from the undrafted pool. This can only be done once the draft is over.

#### Stat Lookup

The user is able to look up the stats of a character using *@stats [characterName]* by querying the database.

#### Draft Help

We included two commands to help the user with the drafting process. The first command *@turn* gives whose turn it is to draft. The second command *@open* gives a list of available undrafted characters.

#### Helpful tools

The user can use various calls to get reminders of whose turn it is in the draft, the current score of each player, both global and private messaging, and a list of characters in the game. All of our implemented commands can be found in game by using the *@help* command. We also implemented a lot of checking conditions to make sure the user is entering proper inputs, and giving meaningful feedback when something is wrong.

## UML Diagram

![uml_diagram](https://raw.githubusercontent.com/rdfarwell/Software-Design-Final-Spring-2020/master/FantasySports/FantasySports_UML.png)

## Source Code

[Click here to view source code](https://github.com/rdfarwell/Software-Design-Final-Spring-2020/tree/master/FantasySports/src)