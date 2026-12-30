# Last stand

A first-person shooter that runs in your browser, set across Washington State: occupied Seattle streets, the White Pass mountain road, Cold Harbor, and the Hoh Rain Forest on the Olympic Peninsula.

**Play it:** https://robbiekapoor.github.io/

No install and no build step. It's one HTML file using [three.js](https://threejs.org/), plus an `assets/` folder of models, textures, sky lighting and audio.

## Modes

- **Missions:** a story campaign against Vanguard, a private army that has seized the city, ending with the Hoh Rain Forest and the commander's helicopter.
- **Survival:** hold out through waves of enemies.
- **Rush hour:** open-city driving and racing.

## Controls

| Action | Keys |
|---|---|
| Move | W A S D or arrow keys (Shift to sprint) |
| Look and aim | Mouse (click the game to lock the pointer) |
| Fire | Left click |
| Scope on/off | Right click or Z (scroll zooms the sniper scope) |
| Jump / vault / climb through windows | Space |
| Crouch | C |
| Weapons | 1–6, hold Tab for the weapon wheel, Q for last gun |
| Use: pick up, plant charges (hold), free hostages, drive or ride | E |
| Med kit (once per mission, health below 35) | H |
| Reload | R |
| First / third person | V |
| Pause | Esc |
| Change weather · screenshot | T · K |

The in-game **How to play** screen has the full list.

## Running it yourself

Browsers block loading 3D models from a file opened directly from disk, so serve the folder from any local web server, for example:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## License

The code is MIT licensed (see `LICENSE`). Third-party models, textures, sky lighting and audio in `assets/` keep their own licenses; see `CREDITS.md`.
