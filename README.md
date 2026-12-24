# Saltmere Vale — an open-world lantern quest

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/rismzz/saltmere-vale-open-world-makefun/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/rismzz/saltmere-vale-open-world-makefun/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**The Beacon of Saltmere has gone dark, and you are Wren.** Cross one big seeded island — 3400×2400 world units of harbour, bramblewood forest, whisper marsh, frostpeak snow and ember dunes — on foot, by horse cart, or by skiff. Eight named landmarks (Lantern Harbor, Bramblewood Village, the Beacon, Sunspire Ruins, Whisper Marsh, Frostpeak Shrine, Ember Dunes Oasis, Gullrock Arch) are joined by roads, a river with one plank bridge, farm fields, market stalls and lantern posts. A five-stage quest chain sends you from Mara the harbourmaster with medicine for Elder Bram, into the marsh for three glowing moon-herbs, up to the lighthouse to relight the lamp, and home again for the Lantern Festival.

Everything is drawn procedurally on vanilla canvas — no image files, no libraries, no network requests: gradient sea and wave flecks, biome speckle, windmill sails turning, chimney smoke, a rotating beacon beam, day/night with dusk grading, rain and breeze weather, fireflies, birds, cloud shadows, eight named NPCs with speech bubbles, 30 lantern coins, health and stamina, swimming, sprinting, a quest card with a compass arrow, a live minimap with a dotted gold route, a full map (M), custom markers (Shift+click), pause and help overlays, a festival win screen with score breakdown, and tiny WebAudio chimes.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 in a desktop browser. No build step — the game is plain static files under `game/` and runs fully offline. To hand the entry in locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.

**Controls:** WASD / arrow keys move · click to walk there · Shift sprint · E talk / gather / ride the cart or skiff (E again to hop off) · M big map · Shift+click set marker, X clear · H help · P / Esc pause · Enter start.

---

<sub>Entered on [make.fun](https://make.fun/?ref=aa4mcy45&utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
