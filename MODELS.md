# 3D Models Guide — Dr_M perfum

This project loads real 3D flacon assets from `/models/` when present and automatically falls back to procedural Three.js sculptures if a `.glb` file is missing.

## Expected File Names & Paths

| Perfume | Expected Path | Target Poly Count | Compression |
| :--- | :--- | :--- | :--- |
| **Jean Paul Gaultier – Le Male Le Parfum** | `/models/lemale.glb` | `< 150,000` triangles | Draco (`DRACOLoader`) |
| **Le Sablier – Zeus** | `/models/zeus.glb` | `< 150,000` triangles | Draco (`DRACOLoader`) |
| **Afnan – 9 PM Night Out** | `/models/9pm.glb` | `< 150,000` triangles | Draco (`DRACOLoader`) |

## Recommended Sources & Workflows

1. **Sketchfab (Downloadable GLB/GLTF)**: Search for perfume flacons or sculptural bottles with permissive licenses, decimate in Blender to under 150k triangles, and export as `.glb` with Draco compression enabled.
2. **TurboSquid**: Source high-detail bottle/cap/atomizer meshes, normalize scale and orientation in Blender so the base sits at `Y = 0` facing `+Z`, and export as `.glb`.
3. **Image-to-3D AI Generators (Meshy / Tripo / Hunyuan3D)**:
   - Feed the reference bottle photo into Meshy, Tripo, or Hunyuan3D to generate base 3D geometry.
   - Clean up topology, re-UV, separate or name parts clearly (`body`, `cap`, `nozzle`, `rope`, `charm`, `collar`), and keep triangle count under `150k`.
4. **Custom Blender Commission**: Provide the 3 reference photos plus material callouts (glossy near-black striped glass + gold collar/cap for Le Male; frosted amber hourglass + Greek-key bands + white rope + lightning bolt charm + stepped crown cap for Zeus; speckled granite slab + sphere cap + front `"9pm Night Out"` label for Afnan).

## GitHub Pages Deployment Notes

- Place `index.html`, `MODELS.md`, and the `models/` folder in your repository root.
- Ensure `.glb` files are committed cleanly (not ignored by `.gitignore`) and served over HTTPS.
- Because `index.html` uses ES modules and external CDNs (`cdn.jsdelivr.net`, `gstatic.com`, `fonts.googleapis.com`), no local bundler step is required to host on GitHub Pages.

## Loading switch

The page only requests these files when `CONFIG.assets.useModelFiles` is set to `true` inside `index.html` (near the top of the script, in `CONFIG.assets`). While it is `false` the site builds the bottles procedurally and makes no request to `/models/`, so the console stays clean. Set it to `true` after you add the `.glb` files.
