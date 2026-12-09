# Empire District

A browser-based city-building simulator prototype.

## Current city systems

- Main menu with new-city and continue options.
- Open 45 × 45 building grid with custom-built road network.
- Procedurally generated rolling terrain, varied grass/dirt/rock tones, and tree clusters around the city.
- Wider streets with sidewalks, curbs, lane markings, junctions, and pedestrian crossings.
- Roads are laid by the player: choose a start and end cell, preview the route, then confirm construction.
- Buildings need to connect to the road network.
- City activity scales with the resident population: residents influence the number of civilian vehicles and pedestrians.
- Multiple vehicle types: private cars, vans, delivery vehicles, buses, and trucks. Vehicles follow road connections and slow down to keep a safer following distance.
- Pedestrians walk along sidewalks with walking animation and correct facing direction.
- A police station dispatches patrol cars with flashing lights when the city has a connected road network.
- Parking is a constructible lot with marked bays and parked cars.
- Demolition returns 40% of a building's base cost and creates a short-lived voxel debris effect.
- New buildings rise during a scaffolded construction animation.
- Residential, commercial, industrial, public-service, and infrastructure construction categories.
- Seventeen procedural building types built from Three.js geometry and custom SVG interface icons.
- Multi-cell footprints, rotation with **R**, building inspection, and upgrades.
- Smooth camera rotation, wheel and pinch zoom, and on-screen zoom controls.
- Browser saves include both buildings and the player-built road network.

## Controls

- **Infrastructure → Road construction:** click a start cell, then an end cell to preview a street route. Confirm to pay and build it.
- **Place a building:** choose a category and building, select a cell, check the green/red footprint preview, then confirm.
- **Road access:** building footprints must touch a player-built road.
- **Rotate:** press **R** while choosing a building.
- **Demolish:** select a building and use the demolition button in its details panel.
- **Camera:** drag to rotate, use the mouse wheel or pinch to zoom, or use the on-screen +/− controls.

## Run locally

Open `index.html` in a modern browser. An internet connection is required to load Three.js from the CDN.

## Publish with GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub Pages publishes the site at:

https://epar21053-maker.github.io/empire-district/

## Notes

This is an evolving prototype. Traffic movement uses a lightweight road-graph model with basic spacing and population-based density; it is not a full traffic simulation yet. More advanced terrain sculpting, intersections/signals, zoning demand, public transport, services coverage, and detailed economic simulation can be developed next.
