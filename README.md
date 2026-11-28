# Globe Conquest (v1)

A shared-world globe game: pick a country, tap tiles to conquer them, climb a live leaderboard. Works on phone and desktop.

## What's in v1
- 3D globe with ~7,900 land tiles (three.js, drag to rotate, pinch/scroll to zoom, tap a tile to claim it)
- One global world for everyone, synced live over WebSocket (Cloudflare Durable Object)
- Energy bar: max 60, refills 1 per 3 seconds, each click costs 1
- Conquering: claim empty tiles, take tiles from other players
- Fortify: own every tile of a country (3+ tiles) to put 1 shield on each; shields need one extra click
- Missions (feed the leaderboard): claim 10 tiles, conquer 5 tiles from other countries, fortify a country
- Live leaderboard for players and for countries
- Guest play (random token saved in the browser); the world is saved and survives restarts

Not built yet: Google/email sign-in (2x refill is already in the server code, waiting on login), quizzes, lucky drops, power-ups, stacked shields.

## Run it on your computer
```
npm install
npm run dev        # opens http://127.0.0.1:8787
npm test           # needs the dev server running
```

## Put it online for free (Cloudflare)
1. Make a free account at cloudflare.com
2. `npx wrangler login`
3. `npm run deploy`  -> you get a free `globe-game.<your-name>.workers.dev` address

Later, to use a `.lol` domain: buy it, add it to Cloudflare, then in the Worker's Settings -> Domains add it as a custom domain. The game code doesn't change.

## Where to change things
- Game numbers (energy, refill speed, missions, fortify size): top of `src/worker.js`
- Look and controls: `public/game.js` and `public/index.html`
- Rebuild the globe tiles (more tiles = more detail): `tools/bake.mjs`, then `npm run bake`

## Known limits
- Free Cloudflare plan: roughly a few hundred players online at once, and a daily message quota
- Two accounts could trade a tile back and forth to farm missions; needs an anti-farm rule once sign-in exists
- The 110m country map misses a few tiny countries and islands
