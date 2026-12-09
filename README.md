# 2048

A portable, offline-capable implementation of Gabriele Cirulli's 2048, with a
browser UI and a reusable JavaScript rules engine. No build step or third-party
dependencies are required.

## Play

- Double-click `index.html`, or run `node serve.js` and open http://localhost:5173.
- Arrow keys, WASD, or swipe. `Z` undoes a move. Score and best score persist across reloads.
- Share the whole folder for the full app, or `index.html` + `engine.js` for the core game.
- A modern browser is required. Node.js is needed only for the optional local server and rule tests.

### Offline use and saved data

Opening `index.html` directly runs the game without a server. When served from a
browser-supported service-worker origin, `sw.js` caches the app assets locally
and refreshes same-origin resources in the background when a connection is
available. Keep `manifest.json`, `sw.js`, and `icons/` with the app for this mode.

The in-progress game and best score are stored in this browser's `localStorage`;
the service worker also uses browser Cache Storage. Undo history is kept only
for the current page session. Clearing site data removes saved progress, scores,
and cached assets. There is no account, backend, or analytics integration.

## Choose the right smoke check

- **Game rules only:** from the repo root, run `node test.js`. This validates engine behavior, not the browser.
- **Browser controls:** open `index.html`, make a move, undo with `Z`, and check the score and board. For a repeatable save test, serve the folder and use the same browser profile and origin.
- **Offline cache:** run `node serve.js`, open the printed localhost URL once online, then verify that the service worker is active before testing a reload offline. Opening the HTML file directly does not test the service worker.
- Stop the local server with Ctrl+C when finished. Keep any existing game intact by testing in a disposable browser profile.

## Rules (verified against the original source)

| Rule | Value |
|---|---|
| Board | 4 × 4, starts with 2 tiles |
| New tile after each valid move | one tile, on a uniformly random empty cell |
| New tile value | 2 with probability 0.9, 4 with probability 0.1 |
| Merge | equal tiles that collide become one tile of double value; a tile made by a merge cannot merge again in the same move |
| Merge order | resolved from the edge the tiles move toward: `[2,2,2,_]` left → `[4,2]`, `[2,2,4]` left → `[4,4]` |
| Valid move | at least one tile must move or merge, otherwise nothing happens |
| Score | plus the value of every tile created by a merge |
| Win | first 2048 tile; "Keep going" continues past it |
| Game over | no empty cell and no adjacent equal tiles |

Run the rule tests with:

```bash
node test.js
```

## Driving the game from code (LLM / RL training)

`engine.js` is pure logic with no DOM, usable from Node or the browser.

```js
const Game = require('./engine.js');
const game = new Game({ seed: 42 });          // seed is optional; omit for Math.random
while (!game.over) {
  if (game.won) game.continueAfterWin();       // play past 2048
  const s = game.getState();                   // { grid, score, moves, maxTile, legalMoves, won, over, terminal }
  const dir = s.legalMoves[0];                 // your policy goes here: 'up' | 'right' | 'down' | 'left'
  const r = game.move(dir);                    // { moved, gained, score, merged, spawned, won, over, ... }
  const reward = r.gained;                     // score delta is the natural reward signal
}
console.log(game.score, game.maxTile());
```

Useful extras: `game.clone()`, `game.serialize()` / `Game.fromState()`, `Game.fromGrid(grid)`,
`game.canMove(dir)`, `game.toString()`. Seeded games are fully reproducible.

In the browser the same instance is exposed as `window.game`, and `window.ui.move('left')`
plays a move with animation, so an agent can drive the visible page too
(`ui.state()`, `ui.newGame()`, `ui.undo()`, `ui.keepGoing()`).

## Files

- `index.html` – the game UI (single page, loads `engine.js`)
- `engine.js` – rules engine, UMD (browser + Node)
- `test.js` – 21 rule-conformance tests
- `serve.js` – optional zero-dependency static server for local testing
- `manifest.json`, `sw.js`, `icons/` – installable-app metadata and offline asset cache
- [`docs/MECHANICS.md`](docs/MECHANICS.md) – detailed mechanics and implementation reference
