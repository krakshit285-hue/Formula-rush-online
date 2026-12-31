# Formula Rush Online

An original browser-based 3D formula racing game built with Three.js and Node.js.

## Features in this build

- 3D formula-style cars and a circuit with kerbs and start/finish markings
- Stadium, city and desert themed environments
- Day and night lighting
- Easy, Medium and Hard computer opponents
- 5-lap and 8-lap race options, plus free drive
- Chase, high-angle and cockpit camera views
- Keyboard and mobile touch controls for steering, throttle, brake and nitro
- Reverse selection, engine start/stop, horn and gear control
- Race finish credits and locally saved garage upgrades for engine, top speed and brakes
- Basic Socket.IO position sharing when multiple players connect to the same server

## Run locally

```bash
npm install
npm start
```

Open http://localhost:3000 in a modern browser.

## Deploy on Render

Create a **Web Service** connected to this GitHub repository and use:

- Build command: `npm install`
- Start command: `npm start`
- Root directory: leave blank
- Environment: Node

Render assigns the port automatically through `PORT`.

## Important scope notes

This is a playable browser-game build, not a professional-grade motorsport simulator. The cars, environments, engine sound and horn are procedural/synthesized; the stadium crowd is represented by simple 3D spectator blocks. The AI uses scripted racing lines and is not a full racing-line/vehicle-dynamics simulation. Multiplayer shares positions only; it does not yet provide matchmaking, synchronized race sessions, accounts or authoritative collision physics. Garage progress is saved in the player's browser on that device. Three.js is loaded from jsDelivr, so the first load requires internet access.
