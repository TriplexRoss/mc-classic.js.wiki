## JS code
* All of the JavaScript code is bundled using browserify
* The node.js library babylon is used
* WebSockets are used for in-game communication
* XHR connections are used to start games
* There's 9 XHR calls (Don't know if they repeat or not)
* There possibly is encryption in the client connection
* The code was bundled by someone who goes by the name of Fedor Indutny (username: jifeng) on macOS.

Here's my understandings of how a player joins or creates a server.
1. User opens up https://classic.minecraft.net or their shared link for the game
2. A REST API is used to initialize the player
3. A separate websocket is used to update blocks, entities, and other parts of the world.