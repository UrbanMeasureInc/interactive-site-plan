# Full Site · Interactive 3D Building Map

A responsive Three.js viewer for the supplied **Building_Rebuild.glb** complete site model. Its controls follow the reference map: building and floor selectors, zoom in/out, reset view, orbit and zoom gestures, hover labels, and click-to-select details. It starts with the full masterplan visible.

## Firefox WebGL troubleshooting

The viewer first requests a low-power WebGL context without antialiasing, then retries with default power settings. If Firefox still reports `FEATURE_FAILURE_WEBGL_EXHAUSTED_DRIVERS`, it displays a recovery message instead of leaving the loading spinner running. Close other 3D viewer tabs and restart Firefox. If it persists, turn on hardware acceleration in **Settings → General → Performance** and update the graphics driver. This is a browser/GPU context failure, not a broken GLB.

## Blender and browser color matching

The viewer keeps the GLB's embedded texture maps and glTF color-space assignments intact. It uses Three.js AgX tone mapping, a neutral studio environment for image-based fill lighting, balanced key/fill lights, multisample antialiasing when available, and the GPU's maximum anisotropic texture filtering. These settings reduce jagged edges and texture shimmer at oblique camera angles while preserving the GLB maps and base colors. If the GPU cannot create an antialiased context, the viewer retries with a lower-resource context.

## Inspected model structure

The complete uploaded GLB contains:

- 5 building IDs (`Building_01` through `Building_05`)
- 104 mesh objects across 182 nodes
- 9 materials, 20 textures, and 15 embedded images
- Mesh names that identify building, unit and/or floor (where present)
- `EXT_texture_webp` and `KHR_mesh_quantization` extensions
- Site meshes for paths, roads, grass, earth, floor, and related features

The viewer reads building, floor, and unit numbers from the actual mesh names. It does not invent unit availability, floor area, price, or leasing information. Site meshes remain visible when filtering so users keep orientation within the full development. The complete GLB is used as supplied; it is not rewritten or downscaled.

## Run locally

Open this folder in a terminal and run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

Upload the contents of this folder into the repository used for GitHub Pages. Keep the model at `assets/models/Building_Rebuild.glb` beside `index.html`. The Three.js modules are imported from jsDelivr. The model is hosted in the repository.
