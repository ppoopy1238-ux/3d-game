# Tokyo Scene assets

The game loader expects these files in this folder:

- `scene.gltf`
- `scene.bin.part1`
- `scene.bin.part2`
- `scene.bin.part3`
- `textures/` (all original texture files)

The original `scene.bin` was split into three binary chunks to make each file small enough for GitHub's browser upload. The game fetches the three parts, joins them in memory, and passes the reconstructed geometry buffer to Three.js GLTFLoader. Keep the part filenames and order exactly as shown.

Upload the three part files alongside `scene.gltf`, and preserve the original texture folder structure. The game will fall back to its built-in test city if any required file is missing.

## Attribution

**Tokyo Scene [Gameready]** by **abhayexe**  
Source: https://sketchfab.com/3d-models/tokyo-scene-gameready-69f46107fc754935b12042625d80f43e  
License shown in the downloaded package: Sketchfab Standard License.

Do not treat this folder or the game as permission to redistribute or extract the source asset. Review the current license and any creator-specific terms before publishing or sharing a build. This repository note is attribution, not a grant of rights.
