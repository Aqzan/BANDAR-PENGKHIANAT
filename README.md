# EARTHFORGE — 3D God Simulator

## Build 007 — Kelantan World View (in progress)

### Implemented
- Interactive 3D Earth globe and Southeast Asia selection.
- Surface preview now builds a real elevation-displaced mesh from Terrarium RGB elevation tiles.
- The play view now loads a local 3 × 3 Terrarium elevation tile area at zoom 10, centered on the selected location.
- Malaysia currently starts around Kelantan (approximately 5.3°N, 102.0°E).
- Camera enters from an aerial angle, with faster wheel zoom, close zoom range, and panning enabled.
- Terrain is rendered with height-based vertex colours; a separate ocean base plane is included.
- Simplified entry flow: globe → choose Southeast Asia or one of 11 countries → enter the 3D terrain view.
- Country selection moves the camera to an approximate local area for that country; Malaysia is the first tuned start area (Kelantan).
- The player remains in God/Observer perspective; no third-person avatar is required.
- Empty world state: no humans, animals, settlements, kingdoms, or civilizations.

### Current limitations
- First playable area is centered on Kota Bharu, Kelantan (approximately 6.125°N, 102.24°E).
- Terrain elevation is combined with real satellite imagery tiles at zoom level 9 to show actual land use, coast, rivers, settlements and surrounding geography in the selected area.
- The local preview covers a 3 × 3 tile area around central Kelantan; it is not the full state boundary or a complete high-resolution state map.
- Other country choices remain approximate regional previews.
- Added simple God Mode terrain tools: raise, lower, flatten, and smooth the terrain by click-and-drag.
- Added local browser save/reset for edited terrain. Saves are device/browser-specific and are not cloud synced.
- The selected area is a local preview, not a complete country map. National borders, continuous terrain streaming, and life simulation are not implemented yet.
- Ocean floor bathymetry is not yet integrated into the mesh; the ocean is currently a base plane.
- No quadtree LOD, tile caching, terrain collision, rivers, vegetation, weather, or life simulation yet.
- Terrain tiles are loaded from the public Terrarium elevation tile endpoint at runtime; an internet connection is required.

### Data encoding
Terrarium RGB elevation decoding:
`elevation_m = (R * 256 + G + B / 256) - 32768`

### Next steps
1. Test the Kelantan aerial view and camera zoom responsiveness.
2. Improve the local terrain coverage and visual quality around Kelantan.
3. Add country outlines and selectable starting areas.
4. Add simple God Mode tools and world interaction.
5. Add creatures and autonomous life simulation in later builds.

## Run
Serve `index.html` via a local web server (e.g. VS Code Live Server) or GitHub Pages. Internet access is required for Three.js and elevation tiles.
