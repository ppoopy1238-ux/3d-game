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
- **1 / 2 / 3** — Select weapon
- **R** — Rebuild the building
- **Esc** — Release the mouse
- **Sound button** — Toggle sound effects

## Weapons

- **Cannon:** fast, accurate kinetic slug with focused impact damage.
- **Rocket:** slower rocket that detonates on impact or after its fuse, with a large radial blast.
- **Wrecking ball:** very heavy physical projectile that smashes and shoves nearby structural pieces.

## Structural destruction

The test building is a connected, three-storey frame with load-bearing columns, beams, floor plates, facade panels, and window panes. Structural joints connect neighboring parts. When damaged parts fail, the game checks which pieces remain connected to the foundations. Unsupported sections detach and fall under gravity, collide with the ground, and break apart further. This is an early structural simulation rather than a full finite-element engineering model.

## Effects and audio

Impacts create dust puffs, flashes, and debris motion. Weapon and collapse sounds are generated locally with the browser Web Audio API, so no external audio files or API keys are needed. Use the in-game sound toggle to mute them.

Freesound is a possible source for a later sound-library pass. Freesound sounds have individual licenses: CC0 can be reused without attribution, CC BY requires creator credit, and CC BY-NC is non-commercial only. Check each sound's license and include its attribution before bundling it. See the [Freesound license FAQ](https://freesound.org/help/faq/) and [API terms](https://freesound.org/docs/api/terms_of_use.html).

## Hosting

Enable **Settings → Pages → Deploy from a branch → main → /(root)**. No backend or build step is required. The game loads Three.js and Cannon-es from jsDelivr, so an internet connection is required.

## Performance

The renderer uses a conservative pixel ratio and shadow-map size to keep the prototype usable on lower-powered Chromebooks. More detailed meshes, textures, audio assets, and larger structures can be added in later passes.
