# EARTHFORGE — 3D God Simulator

Current milestone: **Build 001 — Earth Foundation**

## Current implementation
- Interactive 3D Earth globe (drag to rotate, wheel to zoom).
- Southeast Asia region selection and transition to a relief-map surface preview.
- Empty simulation state: no humans, animals, settlements, kingdoms, or civilizations.
- PC-first browser experience.

## Important scope note
The current Surface View uses the GEBCO_2025 WMS shaded-relief image on a 3D plane. It is **not yet a true elevation-displaced terrain mesh**. The next terrain milestone must ingest elevation values (GeoTIFF/DEM), generate tiled meshes, and implement LOD/streaming. Do not describe Build 001 as completed 3D terrain.

## Geographic extent
Initial Southeast Asia preview extent: 90°E–145°E, 15°S–28°N. This is a practical first regional envelope and can be refined later.

## Data and attribution
- Earth globe texture: Three.js example Earth texture, loaded from the Three.js examples CDN.
- Relief preview: GEBCO_2025 WMS, layer `gebco_2025`, served by the British Oceanographic Data Centre on behalf of GEBCO.
- GEBCO grid is public domain; attribution requested: GEBCO Compilation Group. The WMS service has availability and accuracy disclaimers.

## Next milestones
1. Download and preprocess regional elevation data (Copernicus DEM GLO-30 for land; GEBCO for bathymetry).
2. Build geographic coordinate transforms and tiled elevation meshes.
3. Implement quadtree/LOD terrain streaming and seamless globe-to-surface camera transition.
4. Add terrain materials, rivers, vegetation layers, weather, and time.
5. Only after the world foundation is stable, implement life and civilization simulation.

## Run
Open `index.html` through a local static server (for example VS Code Live Server) or GitHub Pages. An internet connection is required for CDN modules and map services.
