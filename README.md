# Empire District

A browser-based city-building simulator prototype.

## Current city systems

- Main menu with new-city and continue options.
- Open 45 × 45 building grid. The road network is **not pre-generated**.
- Player-built roads: choose the Infrastructure category, select road construction, click a start cell and an end cell, inspect the route preview, then confirm.
- Roads have asphalt, sidewalks, curb edges, centre markings, and junction crosswalks. New buildings must have road access.
- Road-connected traffic with several vehicle models: private cars, vans, delivery vehicles, buses, and trucks.
- Pedestrians walk along the sidewalks and use animated limbs.
- Building a police station dispatches patrol cars with flashing lights.
- Parking is a constructible, income-generating lot with marked bays and parked cars.
- Demolition returns 40% of a building's base cost.
- Residential, commercial, industrial, public-service, and infrastructure construction categories.
- Seventeen procedural building types, built from Three.js geometry and custom SVG interface icons.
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

This is an evolving prototype. Traffic and pedestrian behaviour is a lightweight road-graph simulation, not full traffic engineering yet. The next stages can add traffic lights, road classes, zoning demand, public transport, services coverage, and more detailed city economics.
