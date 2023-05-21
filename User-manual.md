# Starting from IntelliJ

### Starting the server

### Hosting

### Joining

### Lobby

* The host has access to buttons "start game", "load game" and "load deck" (for functionalities see below).
* All players can choose a team and role in the game.
* The game can only start if there are at least 1 spymaster and 1 field operative leader in each team (min. number of players is 4).
* Everyone has access to and the ability to write messages in the public chat.

### Gameplay

* Spymasters see the key of the game and try to help their team by entering phrases into the commit prompt field and how many cards their team should/can reveal. The commit prompt button sends the entered data to all field operatives. They also lose the ability to write messages into the chat, but can still see the chat.
* The field operative leader has access to choice buttons, that, when clicked, represent the team's decision. if correct they can continue guessing until the number of cards committed by the spymaster reaches 0, or they reveal any other card that is not their color.
* The turn is passed from spymaster to team.
* The starting team always has one more card to reveal (starting: 9 cards, second: 8 cards).

### End of game

* The game ends when one team reveals all of their cards or one team uncovers the assassin.
* All actions are frozen but everyone gains access to sending messages to the chat.
* To exit simply close the window.

### Saving the game

* Everyone has access to the save game button. This saves the current game progress to a .cdn file, that can be later loaded by the host of a lobby.

### Loading

* As host, you can load a previously saved game from a .cdn file. You just need to meet the minimal requirements to start the game.

### Custom deck

* As host, you can load a .dck file and start the game with a custom deck. You can make your custom deck by writing custom codenames in the format of 1 word per new line in a .txt file and then renaming it to a .dck file.

### Unexpected disconnecting

* if someone disconnects unexpectedly, similarly to the game end, all actions are frozen except chat and save game. Only way how to continue the game is to save it and then load it in a new session.