# Chesu no Kai backend

The server for my multiplayer chess game. It puts two players in a room, passes moves between them and relays the signalling for their video call. It uses Node, Express and Socket.IO 2.

The frontend is [Chesu-no-Kai](https://github.com/desmonub/Chesu-no-Kai).

## Run it

```bash
npm ci
npm start
```

It listens on `PORT`, or 8000 if that is not set. Games are held in memory, so a restart ends them.

Stay on Socket.IO 2.x. The room code and the frontend client are written for it. With version 4 the client cannot connect, and the room lookup would also need rewriting.

## Credits

The code started from Jack He's [multiplayer-chess-game-backend](https://github.com/ProjectsByJackHe/multiplayer-chess-game-backend). `package.json` names him as author under MIT.
