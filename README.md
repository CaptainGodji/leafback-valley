# Leafback Valley

A tropical island 3D RTS in a single HTML file (custom WebGL2 engine, no build step).
Befriend gentle plant-eating **leafback** dinosaurs, grow your tribe from the Stone Age to the Modern Age,
trade with other tribes and survive the monsters of the night.

**Play:** https://captaingodji.github.io/leafback-valley/

## Modes
- **Single player** – up to 5 bot tribes, pick teams (same team = allies). Map sizes: Tiny (48×48), Small (2× area), Normal (4×), Large (8×).
- **Multiplayer** – 6 slots including the host. Open slots can be players, bots or closed. Use **Co-op** in the lobby to put every player on Team 1 against the bots, or play free for all.
- **Trade** – click another tribe's building (or open *Tribes*) → *Request a trade*. The other side gets a pop-up to accept or decline.
- **Touch** – tap to select/order, long-press to order, drag to pan, pinch to zoom, twist to rotate, side buttons for villagers / soldiers / box select.

## How multiplayer sync works
Live play runs over the **Firebase Realtime Database**:
- The host's browser runs the whole island simulation. Several times a second it streams compact snapshots (units, buildings, resources, effects, tribe stats).
- Other players mirror those snapshots and send their orders (move, gather, build, train, trade) back to the host.
- Each player writes messages into its own small ring buffer (`lv/rooms/<room>/ev/<player>`), and presence lives in `lv/rooms/<room>/pres/<player>`. `onDisconnect()` removes a player's data, so the database stays tiny.
- Players sign in with Firebase **Anonymous** auth; `database.rules.json` only lets signed-in players read and write under `lv/`.

Keep the host's tab open: if the host closes it, the game ends for everyone (a dropped player's tribe is taken over by a bot).

## Use your own Firebase project
1. Create a Firebase project, add a **Realtime Database**, and enable **Authentication → Anonymous**.
2. Paste the rules from `database.rules.json` into *Realtime Database → Rules* and publish.
3. Add a Web app and copy its config into `firebase-config.js`.

The free Spark plan allows 100 simultaneous connections and 10 GB of downloads per month; one hour of a 2–4 player game uses roughly 30–60 MB per guest.
