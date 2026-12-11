# EARTHFORGE — Living World Prototype

## Build 018 — Autonomous Resource Gathering

### Implemented
- Residents have basic hunger, energy and social needs.
- Residents pause for eating when they have food, rest when energy is low, and socialize when they meet.
- Residents autonomously walk to nearby trees and gather wood.
- Berry bushes provide food; hungry residents seek available bushes when their food supply runs out.
- Trees and berry bushes regrow after harvesting.
- Each resident has a simple personal wood and food inventory.
- Click a resident to inspect their needs, current activity and inventory.
- The world information panel shows total resident wood and food stocks.
- Residents retain gender-specific random names, floating labels, basic house visits and simple collision with trees and completed house walls.

### Prototype limitations
- Gathering is a lightweight timed interaction; chopping tools, carried-resource animations, storage buildings and a real construction material economy are not implemented yet.
- Food is represented by collectible berries; there is no cooking, farming or food spoilage.
- The three house construction sites remain scripted and do not yet consume the wood residents collect.
- Residents use simple rule-based behaviours, not genuine consciousness, complex planning or advanced pathfinding.
- House entry/exit and collision are still basic prototype behaviours.

### Controls
- Drag: orbit camera
- Mouse wheel: zoom
- Click a resident: inspect needs, activity and inventory
- Bottom buttons: reset camera, toggle labels, hide information panel

### Run
Open `index.html` through GitHub Pages or a local static web server. Three.js is loaded from jsDelivr, so an internet connection is required.
