# Empire District

A browser-based city-building simulator prototype.

## Latest update

- Replaced the uneven procedural heightmap with a **flat, continuous 420 × 420 landscape**.
- Expanded the playable city grid from 45 × 45 to **75 × 75 cells**.
- Reworked the grass palette with vivid greens, a stronger blue daytime sky, and a much darker navy night.
- Increased saturation of building paint and refreshed road/pavement colors.
- Simplified map navigation: left mouse drag or one-finger swipe pans the fixed-angle map; mouse wheel and two-finger pinch zoom.
- Added a dedicated **Map overview** button to exit road/building placement mode.
- Added four-way 90° building rotation with an on-screen button or keyboard **R**; old saves remain compatible.
- Added synthesized sound effects for building, road construction, rotation, and demolition, with a sound toggle.
- Added an automatic 24-hour day/night cycle (one in-game day is four real minutes), with saturated daylight, deep night, moonlight and night fog.
- Rebuilt street lamps as sidewalk-mounted fixtures with bases, curved outreach arms, lantern housings and downward light. Windows glow warmly at night; night lighting now uses deep blue ambience and moonlight.
- Added a clock to the top toolbar.

## City systems

- Main menu with new-city and continue options.
- Player-built road network; roads are not pre-placed.
- Buildings need to connect to the road network.
- Wider streets, sidewalks, curbs, lane markings, junctions, and pedestrian crossings.
- Population-driven civilian traffic and pedestrians.
- Sedan, van, delivery vehicle, bus, truck, and police patrol vehicle types.
- Pedestrians walk along sidewalks with walking animation.
- Police station dispatches patrol cars.
- Constructible parking lots with marked bays; cars arrive gradually, turn into a bay, and park aligned with the markings, including when the lot is rotated.
- More detailed building facades, framed windows, roof details, entrances, storefront awnings, layered trees, and improved vehicle bodywork.
- Scaffolded building construction animation.
- Voxel debris demolition effect.
- Residential, commercial, industrial, public-service, and infrastructure buildings.
- Multi-cell footprints, rotation, building inspection, upgrades, and demolition.
- Browser saves include buildings and player-built roads.

## Controls

- **Overview mode:** drag with the left mouse button or swipe with one finger to move around the map.
- **Zoom:** mouse wheel, on-screen +/− controls, or two-finger pinch.
- **Build a road:** choose Infrastructure → Road construction, select start and end cells, then confirm.
- **Place a building:** choose a category and building, select a cell, rotate through four directions with **R** or the on-screen button, then confirm.
- **Inspect a building:** tap/click it in overview mode.
- **Demolish:** select a building and use its details panel.
- **Sound:** use the speaker button in the top toolbar.

## Run locally

Open `index.html` in a modern browser. An internet connection is required to load Three.js from the CDN.

## Publish with GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save.

https://epar21053-maker.github.io/empire-district/

## Notes

This is an evolving prototype. The day/night cycle and audio are client-side effects; sound effects are synthesized with Web Audio and do not require external audio files.
