# EARTHFORGE — Autonomous Settlement Sandbox

## Build 014 — Residents Build Their Own Town

The world starts as a completely empty, flat grass field. Residents autonomously begin constructing a small settlement over time.

### Included
- Plain flat grass field at the start.
- Ten stylized male and female residents.
- Residents walk around independently and can pause/socialize.
- A basic autonomous construction system: selected residents walk to work sites and build three small houses in stages (foundation, frame, walls, roof).
- Construction happens gradually after the world starts; no player placement is needed.

### Current simulation limits
- This is a first prototype of autonomous building, not a full economic simulation.
- Materials are abstracted; residents do not yet visibly chop trees, mine stone, carry supplies, or operate tools.
- Building placement and construction jobs are scripted for this prototype.
- No roads, trees, rivers, farms, vehicles, animals or other environment props at the start.

### Controls
- Drag: orbit camera
- Mouse wheel: zoom
- Bottom buttons: reset camera, toggle labels, hide information panel

### Run
Open `index.html` through GitHub Pages or a local static web server. Three.js is loaded from jsDelivr, so an internet connection is required.
