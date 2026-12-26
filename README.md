<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="docs/header-phone.svg">
  <img src="docs/header.svg" width="960" alt="Chesu no Kai backend. A move made on one board travels through the server and appears on the other one.">
</picture></p>

I'm not working on this anymore. The code is here as I left it.

# Chesu no Kai backend

The server for my multiplayer chess game. It puts two players in a room, passes moves between them and relays the signalling for their video call. It uses Node, Express and Socket.IO 2.

The frontend is [Chesu-no-Kai](https://github.com/desmonub/Chesu-no-Kai).

## Run it

```bash
git clone https://github.com/desmonub/Chesu-no-Kai-backend.git
cd Chesu-no-Kai-backend
npm ci
npm start
```

It listens on `PORT`, or 8000 if that is not set. Games are held in memory, so a restart ends them.

Stay on Socket.IO 2.x. The room code and the frontend client are written for it. With version 4 the client cannot connect, and the room lookup would also need rewriting.

## Events

| The client sends | The server does |
|---|---|
| `createNewGame` | opens a room and answers with its ID |
| `playerJoinGame` | joins the room and starts the game once two players are in it |
| `new move` | sends the move to the room as `opponent move` |
| `request username`, `recieved userName` | trade the players' names |
| `callUser`, `acceptCall` | pass on the signals of the video call |

## Credits

The code started from Jack He's [multiplayer-chess-game-backend](https://github.com/ProjectsByJackHe/multiplayer-chess-game-backend). `package.json` names him as author under MIT.
