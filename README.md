# Empire District

A browser-based city-building simulator prototype.

## Current features

- Main menu with **New City** and **Continue**.
- Large 45 × 45 city grid arranged in blocks.
- Two-cell-wide road network with sidewalks and lane markings.
- Animated cars and pedestrians moving around the city.
- Four construction categories: residential, commercial, industrial, and public services.
- Sixteen procedural 3D building types, drawn from Three.js geometry (no emoji or stock building icons).
- Select a building, choose a cell, inspect the green/red placement preview, then explicitly confirm construction.
- Multi-cell footprints, rotation with **R**, building inspection, and upgrades.
- Smooth camera rotation, wheel zoom, touch pinch zoom, and on-screen zoom controls.
- Browser save, manual save, and autosave.

## Controls

- **Select a building** from the construction dock.
- **Move the pointer** over the map to preview placement.
- **Click/tap a cell** to select the footprint.
- **Green** means the footprint is available; **red** means blocked or unaffordable.
- Press **Confirm** to build, or **Cancel** to back out.
- Drag to rotate the camera; use the mouse wheel or pinch to zoom.
- Press **R** to rotate a building footprint.

## Run locally

Open `index.html` in a modern browser. An internet connection is required to load Three.js from the CDN.

## Publish with GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub Pages publishes the site at:

https://epar21053-maker.github.io/empire-district/

## Notes

This is an evolving game prototype. Economy balance, richer city services, construction effects, sound, and platform-specific integrations can be expanded in later versions.
