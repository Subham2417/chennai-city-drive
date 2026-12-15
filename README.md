# Chennai City Drive — Open World

A free, browser-based 3D driving prototype set in a fictionalised Chennai-inspired city. Built with Three.js and designed to publish on GitHub Pages.

## Play locally
Because the game uses JavaScript modules, open it through a local web server rather than double-clicking `index.html`.

### Quick option (Python)
```bash
python3 -m http.server 8000
```
Then visit http://localhost:8000

## Publish free with GitHub Pages
1. Create a new public repository on GitHub, for example `chennai-city-drive`.
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait a minute or two. Your game will be available at:
   `https://YOUR-USERNAME.github.io/chennai-city-drive/`

## Controls
- **W / Up Arrow:** accelerate
- **S / Down Arrow:** reverse / brake
- **A / D** or **Left / Right:** steer
- **Shift:** boost
- **C:** switch to the next vehicle
- **R:** reset to the city centre
- **Mouse drag:** look around
- On touch screens, use the on-screen direction buttons.

## Included
- Chennai-inspired street grid, Marina-style coastline, beach, city blocks and landmark-style buildings
- Six selectable vehicle types: sport coupe, sedan, SUV, motorcycle, auto-rickshaw and bus
- Ambient moving traffic and pedestrians
- Speed and neighbourhood HUD
- Desktop and mobile controls

## Notes
This is an original, lightweight prototype—not an official GTA product or a recreation of GTA 6. It uses procedural low-poly city assets and requires an internet connection to load the Three.js library and the title-screen background image. The city is fictionalised and not a precise map of Chennai.
