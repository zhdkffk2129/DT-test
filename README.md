# Vampire Vibe Canvas Prototype

Vanilla JavaScript and HTML5 Canvas bullet-heaven prototype inspired by Vampire Survivors-style survival runs.

## Run

Open `index.html` in a browser, or serve the folder with a static server.

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

Then open:

```text
http://127.0.0.1:8765/index.html
```

## Controls

- Move: `WASD` or arrow keys
- Dash: `Space`
- Shop: `B`
- Pause: `Esc`
- Level-up cards: `1`, `2`, `3`
- Reroll: `R`
- Skip: `X`
- Banish: `B`
- Profiler: `F4`

## Current Highlights

- Character selection with different starting weapons
- Object pools for enemies, projectiles, loot, particles, props, and weapon effects
- Spatial hash collision checks
- Magic projectile, thrown water flask zone, aura, and boomerang weapon paths
- Boss spawn, boss patterns, event waves, air strikes, interactable shrine and merchant
- Local ranking and run summary
- Canvas-only HUD, level-up card UI, pause menu, shop, and profiler
- Optimized half-size PNG assets while preserving in-game draw sizes

## Sharing Notes

This folder is ready to publish as a static web game. For GitHub Pages, upload the folder to a repository and enable Pages from the repository settings with the root folder as the source.
