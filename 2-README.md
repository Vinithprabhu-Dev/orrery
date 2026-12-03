# Orrery

An interactive 3D solar system in a single self-contained HTML file. No libraries, no build step, just a canvas.

- Real Keplerian orbits from the JPL J2000 mean elements (Mercury to Pluto), solved every frame
- Scrub 1900 to 2100, or run time forward and backward from hours per second to years per second
- Tap any planet to fly to it, with live distance and orbital speed, and its moons on their orbits
- Saturn and Uranus rings, a 1,400 rock asteroid belt, comet-style orbit trails
- Drag to orbit the camera, pinch or scroll to zoom, number keys 1-9 to jump between worlds, space to pause
- Deep links: `#earth`, `#saturn`, and so on

Distances are compressed with a square-root scale so the whole system fits on one screen. Planet sizes are exaggerated for the same reason.
