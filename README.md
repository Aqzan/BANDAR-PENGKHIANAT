# EARTHFORGE — Living World Prototype

## Build 016 — Residents, Nature and Homes

### Implemented
- Male residents receive randomly shuffled male names; female residents receive randomly shuffled female names.
- A winding river and clusters of trees are present in the grassy world.
- Residents have basic autonomous routines: walking, resting, socializing and construction work.
- Houses are built in stages and include an interior floor and a doorway.
- Residents can visit completed houses and spend a short time inside.
- Basic collision checks prevent residents from passing through tree trunks and completed house walls; the doorway remains an opening.

### Prototype limitations
- This is a lightweight rule-based simulation, not genuine consciousness or advanced life simulation.
- Residents do not yet have persistent family trees, detailed needs, jobs, inventories, memories or a complete economy.
- House entry/exit and collision are simple prototype behaviours; complex pathfinding and robust collision physics are not yet implemented.
- The river and trees are starter environment objects, not a geographically accurate map.

### Controls
- Drag: orbit camera
- Mouse wheel: zoom
- Bottom buttons: reset camera, toggle labels, hide information panel

### Run
Open `index.html` through GitHub Pages or a local static web server. Three.js is loaded from jsDelivr, so an internet connection is required.
