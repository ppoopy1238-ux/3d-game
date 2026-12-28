# Rubble — Structural Destruction Sandbox

A browser-based 3D destruction prototype built with **Three.js** and **Cannon-es**, designed for static GitHub Pages hosting.

## Play

Once GitHub Pages is enabled, open:

`https://ppoopy1238-ux.github.io/3d-game/`

## Controls

- **WASD** — Move
- **Mouse** — Aim
- **Left click** — Fire (or lock the pointer when starting)
- **Space** — Jump
- **Shift** — Sprint
- **1–5** — Select weapon
- **R** — Rebuild the city
- **Esc** — Release the mouse
- **Sound button** — Toggle sound effects

## Weapons

1 rifle, 2 shotgun, 3 rocket launcher, 4 wrecking ball, 5 airstrike.

## City and destruction

Buildings, cars, street lamps and trees break apart. Unsupported building sections collapse. The ground and roads are not destructible. Textures are generated in code.

## Effects and audio

Impacts create dust puffs, flashes, and debris motion. Weapon and collapse sounds are generated locally with the browser Web Audio API, so no external audio files or API keys are needed. Use the in-game sound toggle to mute them.

Freesound is a possible source for a later sound-library pass. Freesound sounds have individual licenses: CC0 can be reused without attribution, CC BY requires creator credit, and CC BY-NC is non-commercial only. Check each sound's license and include its attribution before bundling it. See the [Freesound license FAQ](https://freesound.org/help/faq/) and [API terms](https://freesound.org/docs/api/terms_of_use.html).

## Hosting

Enable **Settings → Pages → Deploy from a branch → main → /(root)**. No backend or build step is required. The game loads Three.js and Cannon-es from jsDelivr, so an internet connection is required.

## Performance

The renderer uses a conservative pixel ratio and shadow-map size to keep the prototype usable on lower-powered Chromebooks. More detailed meshes, textures, audio assets, and larger structures can be added in later passes.
