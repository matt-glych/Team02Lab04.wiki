# 1. DeploymentController.vb
* ### TO DO Comments: 
    * Line 4-5: The DeploymentController controls the players action during the deployment phase.

    * Line 33 : Handles user input for the Deployment phase of the game.
    * Line 78 - 79:  The user has clicked somewhere on the screen, check if its is a deployment and deploy.

    * Line 90:Calculate the row/col clicked

    * Line 109 - 110: Draws the deployment screen showing the field and the ships that the player can deploy.

    * Line 115:Draw the Left/Right and Up/Down buttons

    * Line 126: DrawShips

    * Line 156: Gets the ship that the mouse is currently over in the selection panel.


* ### BUG Comments:
    * Line 118: 'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)

    * Line 119: 'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)

    * Line 123: 'SwinGame.DrawText("L/R", Color.White, GameFont("Menu"), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)

    * Line 122:'SwinGame.DrawText("U/D", Color.Gray, GameFont("Menu"), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)

    * Line 133-135: '    SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
                    Else 
                    '    SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)

    * Line 138 - 139: 
           'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
           'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT)

    * Line 146-147:
            'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)
            'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)
    
   

* ### FIX ME Comments:
     * Line 36 - 38:  Involves selecting the ships, deloying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment

    * Line 82 - 32:  If the click is in the grid it deploys to the selected location with the indicated direction

    * Line 158: The ship selected or none

    * Line 97:if in the area try to deploy

   
    
# 2. DiscoveryController.vb
### TO DO comments: 
* Line 4-5: The battle phase is handled by the DiscoveryController.

* Line 9: Handles input during the discovery phase of the game.

* Line 26: Attack the location that the mouse if over.

*Line 33: Calculate the row/col clicked

*Line 46: Draws the game during the attack phase.

### BUG comments:
* Line 12-13:  Escape opens the game menu. Clicking the mouse will attack a location.

### Fix Me comments: None


# 3.EndingGameController.vb
### TO DO comments:
* Line 4-5:  The EndingGameController is responsible for managing the interactions at the end of a game.

* Line 11: Draw the end of the game screen, shows the win/lose state
* Line 38-39:  Handle the input during the end of the game. Any interaction will result in it reading in the highsSwinGame.

### BUG comments: None
### Fix Me comments: None


# 4.GameController.vb
### TO DO comments:
* Line 4-6:  The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

* Line 19-20: Returns the current state of the game, indicating which screen is currently being used

* Line 31-34: Returns the human player

* Line 42-45: Returns the computer player.

* Line 61: Starts a new game.

* Line 69: Create the game

* Line 72: create the players 

* Line 92: Stops listening to the old game once a new game is started

* Line 102-103:  Listens to the game grids for any changes and redraws the screen when the grids change

* Line 133: Listens for attacks to be completed.

* Line 180-181:  Completes the deployment phase of the game and switches to the battle mode (Discovering state)

* Line 188: deploy the players

* Line 196:  Gets the player to attack the indicated row and column.

* Line 201: Checks the attack result once the attack is complete

* Line 210:  Gets the AI to attack.

* Line 213: Checks the attack result once the attack is complete.

* Line 222-223: Checks the results of the attack and switches to Ending the Game if the result was game over.

* Line 227-228: <remarks>Gets the AI to attack if the result switched to the AI player.</remarks>

* Line 239: Handles the user SwinGame.

* Line 242-244: Reads key and mouse input and converts these into actions for the game to perform. The actions performed depend upon the state of the game.
 
* Line 247: Read incoming input events

* Line 271: Draws the current state of the game to the screen.

* Line 302-303: Move the game to a new state. The current state is maintained so that it can be returned to.

* Line 312:  End the current state and add in the new state.

* Line 321: Ends the current state, returning to the prior state

* Line 328: Sets the difficulty for the next level of the game.

### BUG comments:
* Line 64: Creates an AI player based upon the _aiSetting.

* Line 84: AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged

* Line 96: RemoveHandler _human.PlayerGrid.Changed, AddressOf GridChanged

* Line 198-199: <param name="row">the row to attack</param>
    
                <param name="col">the column to attack</param>

* Line 305:  <param name="state">the new game state</param>

* Line 314: <param name="newState">the new state of the game</param>

* Line 330:  <param name="setting">the new difficulty level</param>


### Fix Me comments:
* Line 53 - 56 : bottom state will be quitting. If player exits main menu then the game is over at the start the player is viewing the main menu

* Line 105-106:  <param name="sender">the grid that changed</param>

                 <param name="args">not used</param>

* Line 135-136:  <param name="sender">the game</param>

                 <param name="result">the result of the attack</param>

* Line 138: Displays a message, plays sound and redraws the screen

* Line 184-185: This adds the players to the game before switching state.

* Line 225-226: <param name="result">the result of the lass attack</param>

* Line 274:  What is drawn depends upon the state of the game.




# 5.GameLogic.vb
### TO DO comments:
* Line 3: Opens a new Graphics Window

* Line 6: Load Resources

* Line 11: Game Loop

* Line 19: Free Resources and Close Audio, to end the program.

### BUG comments: None

### Fix Me comments: None


# 6.GameResources.vb
### TO DO comments:
* Line 54: Gets a Font Loaded in the Resources

* Line 64: Gets an Image loaded in the Resources

* Line 74: Gets an sound loaded in the Resources

* Line 84: Gets the music loaded in the Resources

* Line 106-107: The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music. 

### BUG comments:
* Line 56: <param name="font">Name of Font</param>

* Line 66:  <param name="image">Name of image</param>

* Line 76: <param name="sound">Name of sound</param>

* Line 86:  <param name="music">Name of music</param>

* Line 185: SwinGame.DrawBitmapPart(_LoaderFull, 0, 0, fullW, 66, BG_X, BG_Y) 

* Line 192:  SwinGame.DrawTextLines(message, Color.White, Color.Transparent, _LoadingFont, FontAlignment.AlignCenter, TX, TY, TW, TH)

### Fix Me comments:
* Line 57: <returns>The Font Loaded with this Name</returns>

* Line 67: <returns>The image loaded with this name</returns>

* Line 77: <returns>The sound with this name</returns>

* Line 87: <returns>The music with this name</returns>



# 7.GameState.vb
### TO DO comments: 
* Line 2-4: The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

* Line 9: The player is viewing the main menu.

* Line 14: The player is viewing the game menu

* Line 19: The player is looking at the high scores

* Line 24: The player is altering the game settings

* Line 29: Players are deploying their ships

* Line 34:  Players are attempting to locate each others ships

* Line 39:  One player has won, showing the victory screen

* Line 44: The player has quit. Show ending credits and terminate the game


### BUG comments: None 
### Fix Me comments: None


# 8.HighScoreController.vb
### TO DO comments:
* Line 5: Controls displaying and collecting high score data.

* Line 15-16: The score structure is used to keep the name and score of the top players together.

* Line 23: Allows scores to be compared to facilitate sorting

* Line 26: <returns>a value that indicates the sort order</returns>

* Line 41: Loads the scores from the highscores text file.

* Line 57: Read in the # of scores

* Line 79: Saves the scores back to the highscores text file.

* Line 105: Draws the high scores to the screen.

* Line 133: Handles the user input during the top score screen.

* Line 143: Read the user's name for their highsSwinGame.

* Line 166: Read the text from the user 


### BUG comments:
* Line 123: for scores 1 - 9 use 01 - 09

* Line 145: <param name="value">the player's sSwinGame.</param>


### Fix Me comments:
* Line 8: Data is saved to a file.

* Line 25: <param name="obj">the object to compare to</param>

* Line 44-48: The format is
        # of scores
        NNNSSS
        Where NNN is the name and SSS is the score

* Line 82-86: The format is
        # of scores
        NNNSSS
        Where NNN is the name and SSS is the score

* Line 147: This verifies if the score is a highsSwinGame.



# 9.MenuController.vb
### TO DO comments:
* Line 3-6:  The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

* Line 52: Handles the processing of user input when the main menu is showing

* Line 59:  Handles the processing of user input when the main menu is showing

* Line 71: Handle input in the game menu.

* Line 81: Handles input for the specified menu.

* Line 113: Draws the main menu to the screen.

* Line 116: Clears the Screen to Black

* Line 123: SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50

* Line 133: Draws the settings menu to the screen.

* Line 147: Draw the buttons associated with a top level menu.

* Line 155: Draws the menu at the indicated level.

* Line 189: Determined if the mouse is over one of the button in the main menu.

* Line 198: Checks if the mouse is over one of the buttons in a menu.

* Line 212: A button has been clicked, perform the associated action.

* Line 228: The main menu was clicked, perform the button's action.

* Line 245: The setup menu was clicked, perform the button's action.

* Line 262: The game menu was clicked, perform the button's action.




### BUG comments:
* Line 83-85:

* Line 96: 'IsMouseOver the i'th button of the menu

* Line 104: 'none clicked - so end this sub menu

* Line 117: SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50

* Line 127: SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)

* Line 140: SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)

* Line 149: <param name="menu">the index of the menu to draw</param>

* Line 157-159:

* Line 175: SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)
 
* Line 191: <param name="button">the index of the button to check</param> 

* Line 200-202:

* Line 214-215: <param name="menu">the menu that has been clicked</param>
                <param name="button">the index of the button that was clicked</param>

* Line 230: <param name="button">the button pressed</param>

* Line 247:  <param name="button">the button pressed</param>

* Line 264: <param name="button">the button pressed</param>



### Fix Me comments:
* Line 86: <returns>false if a clicked missed the buttons. This can be used to check prior menus.</returns>

* Line 203: <returns>true if the mouse is over the button</returns>


# 10.UtilityFunctions.vb
### TO DO comments:
* Line 38:  Determines if the mouse is in a given rectangle.

* Line 51: if the mouse is inline with the button horizontally

* Line 53: Check vertical position

* Line 63:  Draws a large field using the grid and the indicated player's ships.

* Line 73: Draws a small field, showing the attacks made and the locations of the player's ships

* Line 87: Draws the player's grid and ships.

* Line 106: Draw the grid

* Line 146: Draw the ships

* Line 175: The message to display

* Line 189: Draws the message to the screen

* Line 196: Draws the background for the current state of the game


### BUG comments:
* Line 65-67:

* Line 75-76:

* Line 101: SwinGame.FillRectangle(Color.Blue, left, top, width, height)

* Line 121: If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP



### Fix Me comments:
* Line 44: <returns>true if the mouse is in the area checked</returns>
   

