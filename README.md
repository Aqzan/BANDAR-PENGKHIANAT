# EARTHFORGE — Living World Prototype

## Build 019 — House Entry Behaviour Fix

### Implemented
- Residents now receive a clear two-stage house destination: approach the front door, then walk through the doorway.
- The collision corridor now leaves enough space for a resident to pass through the doorway and into the house.
- Residents remain inside for a short visit, then exit through the front and release the house for another visitor.
- Residents already inside are held in the indoor state instead of receiving a new wandering destination.

### Existing systems retained
- Basic hunger, energy and social needs.
- Residents can eat from their food inventory, rest and socialize.
- Residents can autonomously gather wood from trees and food from berry bushes.
- Resources regrow and each resident has a simple wood/food inventory.
- Click a resident to inspect needs, activity and inventory.

### Prototype limitations
- House entry is a simple waypoint-based simulation; there is no full interior navigation or room-level behaviour.
- House construction is still scripted to three fixed sites and does not yet consume gathered wood.
- Gathering uses timed interactions without detailed tool or carrying animations.
- Residents use rule-based behaviour, not genuine consciousness or advanced pathfinding.

### Controls
- Drag: orbit camera
- Mouse wheel: zoom
- Click a resident: inspect needs, activity and inventory
- Bottom buttons: reset camera, toggle labels, hide information panel

### Run
Open `index.html` through GitHub Pages or a local static web server. Three.js is loaded from jsDelivr, so an internet connection is required.
