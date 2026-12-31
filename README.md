# Formula Rush Online

A browser-based 3D Formula racing prototype with keyboard and mobile touch controls, chase camera, lap/time/speed HUD, and a basic Socket.IO room that shares racer positions.

## Run locally

```bash
npm install
npm start
```

Open http://localhost:3000 in a modern browser. Deploy as a **Render Web Service** using build command `npm install` and start command `npm start`.

## Notes

This is an early playable prototype, not a finished commercial-quality simulator. Multiplayer currently synchronizes player positions only; collision, matchmaking, accounts, anti-cheat, and advanced physics are not implemented. Three.js is loaded from jsDelivr.
