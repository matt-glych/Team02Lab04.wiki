# Documentation
Before each function there tends to be a < summary >, < remarks > and < returns > tag in .vs (‘’’) comments notating the intention of the subsequent code.

The documentation is lightly detailed but covers each function with a small explanation of the intended use of the code block/function being detailed.

Overall the raw files contain a large amount of documentation that can be utilized by our team to ensure we understand the intention of the code and will better facilitate our understanding during the current code conversion phase as well as to help us understand the intended correct logic when dealing with potential errors or bugs.

A usefulness rating, U(1-5), will be used to prioritize and notate the usefulness of the documentation offered when compared to the importance of the individual code being documented considering whether or not the level and complexity of the documentation is appropriate for the importance of the individual code.

### Going Forward

After our conversion to C# our team will need to look at also converting the documentation/comments to C#, as well as even creating our own documentation file for battleships similarly breaking down each function and code block into understandable and future proof documentation.

We may also want to look at documenting and annotating the SwinGame library as to fully understand its functionality and how it applies to 'Battleships'. Most likely this will done post conversion and will be performed on the C# version of SwinGame.

# ‘src’ Files:

## Readme.md

Contains build and run instructions. U(2)

## Src > Model > AIHardPlayer.vb 

Contains many relevant comments explaining the AI for hard difficulty, with each function annotated with comment documentation breaking down the pseudocode or general functionality of the code, explains attributes, as well as provides a global outline of the overall intention of the file/script. U(4)

## Src > Model > AIMediumPlayer.vb 

Contains relevant comments explaining the AI for medium difficulty with each function annotated with comment documentation breaking down the pseudocode or general functionality of the code, explains attributes, as well as provides a global outline of the overall intention of the file/script. U(4)

## Src > Model > AIOption.vb 

Contains small comments explaining the different ai levels, not very robust documentation but given the contents size is appropriately lacking. U(1)
 
## Src > Model > AIPlayer.vb 

Contains relevant comments explaining the general AI with each function annotated with comment documentation breaking down the pseudocode or general functionality of the subsequent code, as well as provides a global outline comment of the overall intention of the file/script.  U(4) 

## Src > Model > AttackResult.vb 

Contains relevant comments explaining how an attack is made and returned as a result. U(3)
 
## Src > Model > BattleShipsGame.vb 

Contains relevant comments on the game set up, how the game adds players into a match, how players swap turns and if players are destroyed or not. U(4)

## Src > Model > Direction.vb 

Contains relevant comments on what direction a ship can be, not very robust documentation but given the contents size is appropriately lacking. U(1)

## Src > Model > ISeaGrid.vb
 
Contains relevant comments on the interface of the game grid and what each player can and cant see. U(3)

## Src > Model > Player.vb 

Contains relevant comments on the general player, managing _PlayerGrid and _EnemyGrid as well as checking if ships are destroyed or not. U(4)

## Src > Model > ResultOfAttack.vb
 
Contains relevant comments on how an attacks result is returned and the possible ship states, not very robust documentation but given the contents size is appropriately lacking. - U(1)

## Src > Model > SeaGrid.vb 

Contains relevant comments on how the game grid is set up by the game and how the tile states are initialized. U(4)

## Src > Model > SeaGridAdapter.vb 

Contains relevant comments on how the game changes a sea tile to a ship tile and how the grid adapts to user input and gameplay. U(4)

## Src > Model > Ship.vb 

Contains relevant comments on the ships attributes and information such as shipname, size, number of hits taken, and location. U(5)

## Src > Model > ShipName.vb 

Contains relevant comments on how the game uses enumeration to assign shipnames or types for each ship. U(1)

## Src > Model > Tile.vb 

Contains relevant comments on how the game grid manages each individual tile’s game state, if it’s empty, if its a ship, and if it’s a ship that’s been hit or sunk. U(5)

## Src > Model > TileView.vb 

Contains relevant comments on how each tile will look given its current state. U(2)

## Src > DeploymentController.vb

Contains relevant comments on how the deployment phase of the game works and how players are controlled and initialized. U(5)

## Src > DiscoveryController.vb

Contains relevant comments on how the battle phase of the game works and how players select targets and play out turns. U(4)

## Src > EndingGameController.vb

Contains relevant comments on how the end game interactions are made, as well as drawing the end game screen. U(4)

## Src > GameController.vb

Contains relevant comments on how the game in general is controlled, manages user input and displays the current game state to players. U(5)

## Src > GameLogic.vb

Contains relevant comments on how the game initializes and draws its own windows, also manages whether or not the program has been closed. U(2)

## Src > GameResources.vb

Contains relevant comments on how the game manages its resources, music, images etc. U(4)

## Src > GameState.vb

Contains relevant comments on how the games flow is handled, it deals with menu option viewing and generally tracking the state of the game and where the player is in relation to the menu and options. U(3)

## Src > HighScoreController.vb

Contains relevant comments on how the game collects and stores high score data. U(3)

## Src > MenuController.vb

Contains relevant comments on how the game handles drawing menus and pages for the game as well as facilitating menu selections. U(3)

## Src > UtilityFunctions.vb

Contains relevant comments on how the player uses the mouse to interact with the program - U(2)





