# EARTHFORGE — Living World Prototype

## Build 017 — Basic Resident Needs

### Implemented
- Male residents receive randomly shuffled male names; female residents receive randomly shuffled female names.
- A winding river and clusters of trees are present in the grassy world.
- Residents have basic autonomous routines: walking, resting, socializing and construction work.
- Three houses are built in stages by assigned residents; completed houses include an interior floor and doorway.
- Residents can visit completed houses and spend a short time inside.
- Basic collision checks prevent residents from passing through tree trunks and completed house walls.
- Added three simple needs that change over time: hunger, energy and social interaction.
- When hunger becomes high, residents pause for a short eating action; when energy becomes low, they pause to rest.
- Residents can satisfy social need through brief conversations when they meet.
- Click a resident to inspect their name, gender, current activity and need levels.

### Prototype limitations
- Eating and resting are currently simulated with short actions and visual indicators; there is no food inventory, kitchen, bed or resource production yet.
- Social need is reduced by nearby conversations; there are no persistent friendships or family relationships yet.
- House construction is still scripted to three fixed sites and assigned workers. Residents do not yet gather actual building materials or choose new settlement locations.
- This is a lightweight rule-based simulation, not genuine consciousness or advanced life simulation.
- House entry/exit, collision and navigation are simple prototype behaviours; robust pathfinding and physics are not yet implemented.
- The river and trees are starter environment objects, not a geographically accurate map.

### Controls
- Drag: orbit camera
- Mouse wheel: zoom
- Click a resident: inspect their needs and activity
- Bottom buttons: reset camera, toggle labels, hide information panel

### Run
Open `index.html` through GitHub Pages or a local static web server. Three.js is loaded from jsDelivr, so an internet connection is required.
