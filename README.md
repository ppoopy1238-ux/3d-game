# Rubble — 3D Destruction Sandbox

A browser-based 3D destruction prototype built with **Three.js** and **Cannon-es**. It is designed to run as a static GitHub Pages site.

## Play

Once GitHub Pages is enabled, open:

`https://ppoopy1238-ux.github.io/3d-game/`

## Controls

- **WASD** — Move
- **Mouse** — Aim
- **Left click** — Fire / lock pointer
- **Space** — Jump
- **Shift** — Sprint
- **1 / 2 / 3** — Select weapon
- **R** — Rebuild the test building
- **Esc** — Release the mouse

## Prototype features

- First-person movement and mouse look
- Cannon, rocket, and wrecking-ball weapons
- Building assembled from individual rigid-body blocks
- Gravity, collisions, impulses, friction, and restitution
- Explosive radial impulses and simulated debris
- FPS and building-integrity counters

## Hosting

This project is a static HTML game. Enable **Settings → Pages → Deploy from a branch → main → /(root)**. No backend or build step is required. The game loads Three.js and Cannon-es from jsDelivr, so an internet connection is required.

## Current scope

This is the first physics and gameplay blockout. Models, textures, sound, advanced structural damage, vehicle weapons, and performance tuning can be layered in later.
