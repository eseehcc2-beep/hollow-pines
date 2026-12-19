# Game Shelf

Every game, every version. Site: https://eseehcc2-beep.github.io/hollow-pines/

| Tab | Files |
|---|---|
| Hollow Pines (survival horror) | `versions/hollow-pines-vN.html` (V1-V10), dev log in `DEVLOG.txt` and in the page |
| Drift Kings 3D (racing) | `games/drift-kings/drift-kings-vN.html` |
| Random FPS (shooter) | `games/random-fps/random-fps-vN.html`, desktop Python build in `downloads/` |
| Silicon Architect (hardware engineering sim) | `games/silicon-architect/silicon-architect-vN.html` |
| Game Hub (Python desktop launcher) | `downloads/GameHub.zip` |

Adding a version: put the file at the path above, then copy a `<div class="ver">` row in that game's
"Every version" block of `index.html` (newest first, move `latest` to the new row) and point the hero's Play button at it.
Tabs deep-link with `#hollow-pines`, `#drift-kings`, `#random-fps`, `#game-hub`.

Hollow Pines sound effects: Lo-Fi Horror SFX by the2000demon (CC0). Fonts self-hosted from Fontsource (OFL).
