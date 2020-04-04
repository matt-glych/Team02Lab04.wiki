### File list and descriptions for the Visual Basic version of the Battleships repository.

## Directory/File________________Description
**/**
<pre>
README.txt                           Description of project, requirements and how to run the program.
contributors.txt	             List of contributors to the program
.gitignore	                     Git ignore file
run.sh	                             Shell script used to run the program
build.sh	                     Shell script used to build the program
clean.sh	                     Shell script used to clean the program
out.txt                              /disregard/
</pre>
**/resources**
<pre>
highscores.txt	                     Highscore records for the game are saved to this file
</pre>
**/resources/images**
<pre>
deploy.jpg	                     Background image used for when placing your ships.
deploy_button_hl.png	
deploy_dir_button_horiz.png	     Horizontal button sprites.
deploy_dir_button_vert.png	     Vertical button sprites.
deploy_play_button.png	             Play button used when you finish placing your ships.
deploy_randomize_button.png	     Button sprite used to position a ship at a random location.
discover.jpg	                     Background image used when selecting a place to shoot at.
explosion.png	                     Explosion animation sprite sheet.
loader_empty.png	             Empty loading bar graphic
loader_full.png	                     Full loading bar graphic
main_page.jpg	                     Title screen background image
ship_deploy_horiz_1.png	             Horizontal ship 1 graphic
ship_deploy_horiz_2.png	             Horizontal ship 2 graphic
ship_deploy_horiz_3.png	             Horizontal ship 3 graphic
ship_deploy_horiz_4.png	             Horizontal ship 4 graphic
ship_deploy_horiz_5.png	             Horizontal ship 5 graphic
ship_deploy_vert_1.png	             Vertical ship 1 graphic
ship_deploy_vert_2.png	             Vertical ship 2 graphic
ship_deploy_vert_3.png	             Vertical ship 3 graphic
ship_deploy_vert_4.png	             Vertical ship 4 graphic
ship_deploy_vert_5.png	             Vertical ship 5 graphic
splash.png	                     Water splash animation sprite sheet
</pre>
**/resources/sounds**
<pre>
hit.wav	                             Hit ship sound – plays on a successful hit.
lose.wav	                     Lose the game sound – plays when you lose the game.
sink.wav	                     Ship sink sound – plays when a ship sinks.
watershot.wav	                     Hit water sound – plays when a shot misses a ship.
winner.wav	                     Win the game sound – plays when you win the game.
</pre>
**/src**
<pre>	
DeploymentController.vb	             Controls, draws and handles the deployment phase & user input of ship placement.
DiscoveryController.vb	             Controls, draws and handles the discovery phase & user input of attack placement.
EndingGameController.vb	             Draws and handles the end game phase & user input of end game actions
GameController.vb	             Main game controller. Controls, draws and handles game and game states and reads user and AI input events. Contains methods relating to sound and attacks also.
GameLogic.vb	                     Main game logic loop
GameResources.vb	             Stores all game media resources: Images, Fonts, Sounds and Music
GameState.vb	                     Contains the states of the game. Used to control the actions and view displayed. 
HighScoreController.vb	             Handles the collecting and displaying of high score data. 
MenuController.vb	             Controls, draws and handles the menu of the game & user input of menu items.
UtilityFunctions.vb	             Contains utility methods for drawing and interacting with the Mouse.
</pre>
**/src/Model**
<pre>
AIHardPlayer.vb	                     A type of Ai opponent that knows directions of ships when it found 2 ship tiles and will recognize when it has found multiple ships, shooting all tiles around the found tiles.
AIMediumPlayer.vb	             A type of Ai opponent that can try to destroy a ship if it found it.
AIOption.vb	                     Enum (list) of different AI difficulty settings
AIPlayer.vb	                     A type of Ai opponent. It can deploy ships and shoot.
AttackResult.vb	                     Gives the result after a shot has been made
BattleShipsGame.vb	             Adds players to the game, makes sure ships are ready before starting and allows players to shoot and swaps turns between players. It also check if plyers are destroyed
Direction.vb	                     Enum (list) of different ship orientations, directions
ISeaGrid.vb	                     The interface of a Grid. Allows players to see and attack the opponents grid
Player.vb	                     Holds the player data such as score, shots, hits and misses and the player’s grid and can also see the enemy grid.  This script also handles shooting.
ResultOfAttack.vb	             Enum (list) of different results of an attack
SeaGrid.vb	                     The grid on which the ships are deployed. Used with SeaGridAdapter to mask position of ships.
SeaGridAdapter.vb	             Allows for the change in sea grid view. Allows for changes the grid view,(eg. Hides ships) per player turn.
Ship.vb	                             Holds details about Ship objects including deployment and destroyed statuses, location shipname sizem number of hits taken. Can add, remove tiles.
ShipName.vb	                     Enum (list) of all ships in the game
Tile.vb	                             Tile object containing tile data including if it is a ship and if it has been shot before
TileView.vb	                     Enum (list) of the values that are available for any tile
</pre>
**/lib**
<pre>
/*	                             Swingame libraries
</pre>
