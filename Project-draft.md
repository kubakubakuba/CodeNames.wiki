# Codenames

This project aims to re-create the board game Codenames by Vlaada Chvátil in an online format.

The complete rules of the game can be found [here](https://czechgames.com/files/rules/codenames-rules-en.pdf).

### GUI

After starting the application, the user will have 2 options: _Host game_ or _Join game_.

**Host game** will create a new lobby using the public IP address of the user's machine.

**Join game** will require entering the IP address of an active lobby and will open the lobby page.

**Lobby** will contain a list of connected players (colored accordingly to the team they've already chosen), an option to change the visible name of the user (for all to see), buttons enabling to join the red or blue teams and counts of players who already chose the respective team. The host will also have access to a button with the start_game function (for requirements to start the game see below).

#### Appearance

![Gui_navrh](uploads/3201a63e9c20e491a09459b54fab186d/Gui_navrh.png)

### ![Gui_navrh_2](uploads/8a5374bd9e0b16fd9f58b6acde50953d/Gui_navrh_2.png)Client-Server communication

Using TCP socket, the server facilitates communication between clients directly (chat) and semi-directly (sending the prompt of a spymaster to all other player instances). The server can be local or remote.

The GameController class checks validity of moves and subsequently updates the game.

Simple outline of the Client - Server communication is described below:

![Server_kominikace](uploads/JAVA_SEM_SRV.jpg)

### Class diagram

[Codenames - class diagram](uploads/f2ee2ec7e23c1fcf7985ab4cdc498f38/Codenames\_-\_class_diagram.ncp)

![Codenames\_-\_class_diagram](uploads/aab0ed2ad59940ee861a7b3e21ac1e66/Codenames\_-\_class_diagram.png)(made with [Nclass](https://nclass.sourceforge.net/))

### Game preparation

In the lobby players will choose between 2 teams (red or blue), but the teams have to be balanced out (in a lobby of 4 players, it isn't possible to join a team that already contains 2 players).

The minimum amount of players to start the game is 4.

(Possible variant: players will be able to choose if they want to be a field operative or spymaster)

### Game start

From each team a player will be randomly chosen to become the spymaster. The rest will become field operatives.

All players will be taken to the game room page, where a randomized board of codenames will be assembled out of a predetermined stack of cards.

The spymasters will gain access to the Key (see "The Key" in the rules). The rest of the players gain access to a team-only chat.

### Player interaction and turn course

**The spymasters:** interact only trough a small terminal on their turn able to enter only one word and a card-count. This entry will be visible for all players during the duration of the current teams turn. They are unable to interact with any other elements of the game but can see the chat of their team.

**The field operatives:** can interact with the chat they have access to and with the game board.

Every turn a field operative from a team is granted the ability to choose cards and commit the choices in a sequential manner (meaning the choices are submitted in the way choose card1-commit card1, choose card2-commit card2). The field operatives are unable to choose and commit more cards than the amount given by their spymaster.

After every commit the chosen card will be covered with the card type correspondig to the one found on the key. The turn continues depending on which card has been chosen:

- Current teams colored spy - the turn of the current team continues (unless they've exhauseted the number of card determint by the spymaster).
- Opponent teams colored spy - the turn of the current team immediately ends.
- Civillian - the turn of the current team immediately ends.
- Assasin - the game ends with the opponent team being the victor.

### Game end

The game ends after meeting one of these requirements:

- One team has covered all of their cards.
- One team has chosen the card with the assasin.

After the game has ended, the game will display a message announcing the winner.

### Saving and loading

The progress of the game (including the key, word cards used, number of players participating) will be saved to a text file and will be possible to load in the lobby by the host.

The save file will be present on the hosts machine and they will have an extra option to load a game in the form of a button in the lobby. After loading every player will have to choose which role they played (since this data will not be in the save file).