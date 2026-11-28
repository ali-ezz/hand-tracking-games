# Hand Tracking Games

Five browser games that you control with your hand in front of a webcam, built with MediaPipe Hands, plain JavaScript and the HTML5 canvas.

**Play:** https://ali-ezz.github.io/hand-tracking-games/ (single player; multiplayer needs the local Node server, see below)

![Start menu with a player name field, game selector, game length, Play and Leaderboard buttons, and the Rooms panel](docs/images/menu.png)

## What it does

The page reads the webcam, finds your hand landmarks in the browser with MediaPipe Hands, and uses them as the game input. In the menu the title is "Hand Ninja": enter a name, pick a game and a game length, then allow camera access.

## Features

| Game | What you do |
| --- | --- |
| Ninja Fruit | Slice fruits with your hand and avoid bombs |
| Maze | Guide the player to a highlighted exit |
| Paint | Draw with your index finger; colour, brush size, eraser and clear tools |
| Flappy | Move your finger to control the avatar and stay alive |
| Shape Trace | Trace the outline of a shape to fill it |

- Leaderboard for each game, stored in the browser (`localStorage`)
- Music and sound effects, with a music switch
- Multiplayer rooms (with the Node server): public or private rooms, join by ID, the room admin starts the game for everyone

## How it works

```mermaid
flowchart LR
  A[Webcam] --> B[MediaPipe Hands]
  B --> C[js/game.js]
  C --> D[Canvas]
  C --> E[localStorage leaderboard]
  C <--> F[js/net.js]
  F <-->|Socket.IO| G[server/server.js]
  G --> H[server/leaderboard.json]
```

The right-hand part (`Socket.IO` and the server) is used only when the page is served by `server/server.js`. MediaPipe is loaded from the jsDelivr CDN, so an internet connection is needed. There is no build step.

## Setup and run

```bash
git clone https://github.com/ali-ezz/hand-tracking-games.git
cd hand-tracking-games
```

### Single player

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

### Multiplayer

You need Node.js 20.19 or newer, or 22.12 or newer.

```bash
cd server
npm install
npm start
```

Open http://localhost:3000. The server (Express and Socket.IO) serves the game, runs the rooms and keeps a shared leaderboard in `server/leaderboard.json`. Set `PORT` to use another port. To try it on one computer, open the address in two browser windows and join the same room.

Multiplayer does not work on GitHub Pages or any other static host. The Rooms panel there shows "disconnected".

### Playing from another computer

Browsers allow camera access only on `localhost` or over HTTPS, so remote players need an HTTPS address, for example from an ngrok tunnel. `proxy.js` is a small optional helper that adds the header which skips ngrok's warning page. With the server running, from the project root:

```bash
node proxy.js
```

```bash
ngrok http 8080
```

## What was checked, and what is not verified

Checked in headless Chrome:

- The start menu loads.
- With the Node server running locally, two pages connected, created and joined a room, and both received the game start event.

Not verified: hand tracking and gameplay with a real webcam, sound output, score updates during a multiplayer game, play over ngrok, and mobile browsers. The project has no automated tests.

## Limitations

- The server has no authentication: anyone who can reach it can join public rooms and post any score. It accepts requests from any origin and serves the whole project folder. Do not leave it exposed to the internet.
- Room state is held in memory and is lost when the server restarts.
- `js/game.js` is one large file.
- `js/audio.js` and `js/audio-simple.js` are not loaded by `index.html`.

## Project structure

```text
index.html          page, menu and leaderboard window
js/game.js          game modes, hand tracking, sound, scoring
js/ui.js            Rooms panel
js/net.js           Socket.IO client
js/audio*.js        audio helpers, not loaded by the page
assets/             music and sound effects
server/             multiplayer and leaderboard server
proxy.js            optional ngrok helper
docs/images/        screenshot
```

## Audio credits

The sources and licenses of the audio files are not documented. The only hint found is in the tags of `assets/bgm.mp3`, which name SoundHelix as the artist. The MIT license of this repository should not be assumed to cover the audio. Several sound effect names point to identical audio.

## License

[MIT](LICENSE)
