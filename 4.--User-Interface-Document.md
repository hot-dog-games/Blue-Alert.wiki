# Index
* [UI Document](https://github.com/hot-dog-games/Project-2/wiki/User-Interface-Document-Page#ui-document)
  * [Main Menu](https://github.com/hot-dog-games/Project-2/wiki/User-Interface-Document-Page#main-menu)
  * [Pause Menu](https://github.com/hot-dog-games/Project-2/wiki/User-Interface-Document-Page#pause-menu)
  * [In Game](https://github.com/hot-dog-games/Project-2/wiki/User-Interface-Document-Page#in-game)
  * [End Game Screen](https://github.com/hot-dog-games/Project-2/wiki/User-Interface-Document-Page#end-game-screen)

# UI Document
The UI Document explains the organization, the art and the design of the game UI. It focuses in the main menu, pause menu, in game and end game screen UI. We will use flow diagrams to make the functionality of it. 
## Main Menu
The Main Menu is divided into four different sections:
* __Play:__ The player can choose to start a new game or load a saved one.
* __Options:__ You can change the settings of the game (audio, video).
* __Credits:__ About us and the license used.
* __Exit Game:__ You can close the game and return to the desktop.

The Main Menu screen is a television, as in the original game. At the left part will be distributed the buttons. When the player clicks the "Play" button, two options appears on the television screen : "New game" or "Continue". If the player clicks the "Options" button, the settings of the game are shown in the TV screen. The credits are shown on the TV screen when the "Credits" button is pressed. The "Exit" button opens a panel where the player has to confirm if he/she wants to leave the game.

This is the concept art of the main menu:

<img src="https://github.com/hot-dog-games/Project-2/blob/wiki/Wiki/Media/Images/UI/Main%20Menu%20Concept%20Art.jpg?raw=true" width="598" height="368">

When the mouse is placed over the button, the text color changes to yellow. The font used is C&C Red Alert. If the button is pressed, the television screen changes to a grey noise screen. Afterwards, the option selected appears in the screen.

The next image represents the Main Menu flow diagram:

<img src= "https://github.com/hot-dog-games/Project-2/blob/wiki/Wiki/Media/Images/UI/Flow%20Diagram%20Main%20Menu.png?raw=true" width="666" height="310">

## Pause Menu
When the player presses the "Esc" key in the keyboard or the "Pause" button, the pause menu is opened. The five options in the menu are:
* __Resume:__ The player goes back to the game.
* __Save:__ It saves the game file.
* __Load:__ It loads the previous game state.
* __Options:__ The player can change the game settings.
* __Back to menu:__ The player goes back to the main menu.

The next image represents the Pause Menu concept art:
<img src="https://github.com/hot-dog-games/Project-2/blob/wiki/Wiki/Media/Images/UI/In%20Game%20UI%20Pause.jpg?raw=true" width="593" height="336">

If the player presses the "Options" button, a option menu with video and audio settings subsitutes the current menu.

The next image represents the Pause Menu flow diagram:
<img src= "https://github.com/hot-dog-games/Project-2/blob/wiki/Wiki/Media/Images/UI/Flow%20Diagram%20Pause%20Menu%20UI.png?raw=true" width="666" height="463">

## In Game
We have conserved the UI distribution of the original game, as the vertical UI gives more visual space to the player, since the horitzontal distribution occupies almost one third of the screen. The difference between the original UI and our game UI is the content inside. In __"Name of the Game"__, the player can choose the unit which wants to use. In the left up corner is the minimap, that shows the map. If the player clicks the unit button, the information of the unit is shown at the left down corner. If he/she drag the unit to the game screen while pressing, it changes to a unit character.

The next image represents the In Game UI concept art:

<img src="https://github.com/hot-dog-games/Project-2/blob/wiki/Wiki/Media/Images/UI/In%20Game%20UI.jpg?raw=true" width="598" height="336">

## End Game Screen
The end game screen is shown when the player has defeated all the levels and the final boss. It shows the gold spent, the units used, how many buildings have been build, how many enemies have been killed and how many minutes have lasted the game. The parameters on the screen can change during the development of the game. At the bottom of the screen is a "Go back to menu" button. If the player presses it, it will be send to the main menu.

At the top of the screen, depending on whether the player has won or lost, there's two possible messages:
* __Win message:__ Congratulations, you have defeated the enemy.
* __Lose message:__ Sorry, the enemy has defeat you.