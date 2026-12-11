# EARTHFORGE — 3D God Simulator

## Build 004 — Simple World Selection (in progress)

### Implemented
- Interactive 3D Earth globe and Southeast Asia selection.
- Surface preview now builds a real elevation-displaced mesh from Terrarium RGB elevation tiles.
- Current regional tile mosaic: zoom 4, 3 columns × 4 rows, 128 samples per tile (384 × 512 elevation samples).
- Terrain is rendered with height-based vertex colours; a separate ocean base plane is included.
- Simplified entry flow: globe → choose Southeast Asia or one of 11 countries → enter the 3D terrain view.
- Country selection moves the camera focus to an approximate country location on the regional terrain preview.
- The player remains in God/Observer perspective; no third-person avatar is required.
- Empty world state: no humans, animals, settlements, kingdoms, or civilizations.

### Current limitations
- Country selection currently focuses the camera on an approximate location; national borders and country-specific terrain clipping are not implemented yet.
- The current elevation mosaic is one regional low-resolution preview, not a full-resolution complete country map. The game world and life simulation are not implemented yet.
- This is a regional overview mesh, not yet streamed terrain.
- Current zoom-4 resolution is deliberately balanced and does not represent high-detail local terrain.
- Ocean floor bathymetry is not yet integrated into the mesh; the ocean is currently a base plane.
- No quadtree LOD, tile caching, terrain collision, rivers, vegetation, weather, or life simulation yet.
- Terrain tiles are loaded from the public Terrarium elevation tile endpoint at runtime; an internet connection is required.

### Data encoding
Terrarium RGB elevation decoding:
`elevation_m = (R * 256 + G + B / 256) - 32768`

### Next steps
1. Validate the country-selection and camera-entry flow in the browser.
2. Add accurate country outlines and country-specific terrain areas.
3. Improve the selected country's terrain coverage and detail.
4. Add basic God Mode tools and world interaction.
5. Add creatures and autonomous life simulation in later builds.

## Run
Serve `index.html` via a local web server (e.g. VS Code Live Server) or GitHub Pages. Internet access is required for Three.js and elevation tiles.
