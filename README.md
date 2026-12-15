# NEON BAY — Optimized Sunset Coast Drive

A free, browser-based Three.js driving game for GitHub Pages.

## Replace your existing game
1. Unzip this package.
2. In your GitHub repository, replace `index.html` with this package's `index.html`.
3. Commit to the `main` branch and wait for GitHub Pages to redeploy.
4. Hard refresh the published site: Cmd + Shift + R on Mac.

## Performance changes
- Disabled real-time shadow maps (a major GPU cost).
- Reduced renderer pixel ratio and disabled MSAA antialiasing.
- Reduced traffic from 52 to 18 vehicles and pedestrians from 52 to 16.
- Removed dozens of real-time point lights and hundreds of separate reflective road meshes.
- Reduced palm tree density and simplified vehicle geometry.
- Throttled rendering to about 40 FPS.

## City architecture
The city now has distinct building silhouettes: stepped hotels, glass towers with crowns, low waterfront malls, residential blocks with balcony bands, rooftop structures, neon trim and lit window facades.

## Controls
- W/A/S/D or arrow keys: drive
- Shift: nitro
- C: change vehicle
- R: reset
- Mouse drag: orbit camera

## Publish
GitHub Pages can host this static site for free. No build step is needed; `index.html` is the entry point.
