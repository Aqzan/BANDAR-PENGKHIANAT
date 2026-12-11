# EARTHFORGE — 3D God Simulator

## Build 003 — Terrain Lab (in progress)

### Implemented
- Interactive 3D Earth globe and Southeast Asia selection.
- Surface preview now builds a real elevation-displaced mesh from Terrarium RGB elevation tiles.
- Current regional tile mosaic: zoom 4, 3 columns × 4 rows, 128 samples per tile (384 × 512 elevation samples).
- Terrain is rendered with height-based vertex colours; a separate ocean base plane is included.
- Terrain Lab: switch between elevation and slope visualisation, inspect the mesh in wireframe, and adjust vertical relief exaggeration from 0.5× to 4×.
- Terrain HUD reports the 384 × 512 sample grid and the sampled elevation range.
- Empty world state: no humans, animals, settlements, kingdoms, or civilizations.

### Current limitations
- This is a regional overview mesh, not yet streamed terrain.
- Current zoom-4 resolution is deliberately balanced and does not represent high-detail local terrain.
- Ocean floor bathymetry is not yet integrated into the mesh; the ocean is currently a base plane.
- No quadtree LOD, tile caching, terrain collision, rivers, vegetation, weather, or life simulation yet.
- Terrain tiles are loaded from the public Terrarium elevation tile endpoint at runtime; an internet connection is required.

### Data encoding
Terrarium RGB elevation decoding:
`elevation_m = (R * 256 + G + B / 256) - 32768`

### Next steps
1. Validate tile availability and add robust caching/retry.
2. Integrate Copernicus DEM land elevations and GEBCO bathymetry.
3. Add higher-resolution tile levels and quadtree LOD streaming.
4. Add terrain collision, camera navigation, rivers, vegetation, and environment systems.
5. Begin life simulation only after terrain foundation is stable.

## Run
Serve `index.html` via a local web server (e.g. VS Code Live Server) or GitHub Pages. Internet access is required for Three.js and elevation tiles.
