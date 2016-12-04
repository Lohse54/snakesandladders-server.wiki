Initially, the group was divided into two parts: One group that would manage all the client code and one that would manage the server code. 

The communication protocol is TCP, which is Transmission Control Protocol. This type of networking is a reliable protocol, as it sends the data ordered and checks every data package which goes through the network, and if a package does not arrive it resends the data package - this makes for a slower data stream as the protocol checks every single one of the data packages. 

However, due to some struggles with networking in Unity. our group had to re-do the division of work, and thus everyone in group did things both on the server and the client.
It was also very hard to divide the code evenly between six people, and still maintain a proper 
It should also be noted that everyone did work, that in the end could not used in the final implementation (This can be found on Github). 

The group also had multible problems with github: 
- Sometimes there github refused to syncronise 
- People had problems with committing which resulted in members losing code 
- This resulted in the group using a great deal of time trying to work these problems out
Finally the group decided to ditch github, and work together, with each member contributing to the code with methods. 
This is also the reason while the last pushes were made the way they were - Due to problems with Github. 

This was how the implementation was done:

Tilde Jensen:
Tilde Jensen managed the void Main in the client script, where bool for activation was defined, as well as switch case statements that can quit the lobby and connect to lobby. She also defined if statements in the server that enables the program allow only one player to take their turn at a time.
She was originally placed on the Client team, and researched menu functions to the initially planned menu for the board game.

Mohamed Hussein:
Mohamed Hussein defined the lobby in the client script, which consists of an if statement, that the checks for player names sent from the server. He wrote it for the first player, from where Carol took over. 
In the server script he managed the void Main, which calls the initialization of a new client on a thread.
He was originally placed on the server team, and researched most of the lobby code with Andreas Lohse.


Mikkel Ellerup:
Mikkel Ellerup set variables in the client script and also called the Tcp class. He also defined what should happen the client in case of a winning condition happening. he also called the random class in order to define the dice in the code later on.
In the server he managed the method addClient().
he was originally placed on the client team and researched how to program a dice, the game board and client player movement.

Elisabeth Green:
Elisabeth Green managed the “map” in the client script, and defined which “fields” were snakes, and which were ladders via if statements. She also assigned the “eyes” variable a value, so that it would give the player a value between 1 and 6. 
In the server script she managed the server’s connection to the winning condition in the client.
She was originally placed on the server team and researched how to send information from client to server.

Andreas Lohse:
Andreas Lohse managed the while loop in the client script. The while loop initiates the clients in the game and checks for data sent from the server. Depending on the data received from the server, a client would be notified of the start of a turn of a player. Also the winning conditions. However there were issues with the winning conditions. 
He also managed the communication method in the server script.
He was originally placed on the server team and researched the connection between client and server. He also researched multithreading for both Visual studio and Unity.


Carol Lund:
Carol Lund managed the playing condition for Player2 and Player3 for the lobby. She also defined a while loop in the server script, which made it possible for the program to.
She was originally on the client team and also researched how to make the gamepieces move with a 2D vector in unity. The code based on the 2D vector movement was never used due to the issues with multithreading in Unity and a switch to making it in console. 
