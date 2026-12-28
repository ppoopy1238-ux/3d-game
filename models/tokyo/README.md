# Tokyo Scene assets

The game loader expects the extracted Sketchfab glTF package in this folder:

- `scene.gltf`
- `scene.bin`
- `textures/` (all original texture files)

The game loads `scene.gltf` with Three.js GLTFLoader and cuts the imported geometry into destructible spatial sections at runtime. If the files are absent, the built-in test city remains available.

## Attribution

**Tokyo Scene [Gameready]** by **abhayexe**  
Source: https://sketchfab.com/3d-models/tokyo-scene-gameready-69f46107fc754935b12042625d80f43e  
License shown in the downloaded package: Sketchfab Standard License.  

Do not treat this folder or the game as permission to redistribute or extract the source asset. Review the current license and any creator-specific terms before publishing or sharing a build. This repository note is attribution, not a grant of rights.
