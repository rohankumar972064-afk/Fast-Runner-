# NEON RUSH 3D — Stage 3 Gameplay Upgrade

This is an upgraded version of the supplied Stage 2 project.

## Included
- Procedural 3D cartoon runner and articulated run cycle
- Modern Indian city, elevated city blocks, trees, railway corridor and metro trains
- Three-lane endless-runner gameplay
- Jump over low barriers and slide under overhead barriers
- Collectible coin trails and shield power-up (temporary one-hit protection)
- Increasing run speed, distance and coin HUD
- Pause/resume, game-over and restart screens
- Best distance saved locally in the browser using localStorage
- Keyboard, swipe and on-screen touch controls

## Run
Open `index.html` in a modern browser with internet access. Three.js is loaded from jsDelivr CDN. For Android WebView packaging, allow internet access or bundle Three.js locally.

## Controls
- Left / Right arrows or A / D: change lane
- Up / Space: jump over low barriers
- Down / S: slide under overhead barriers
- Swipe: left/right/up/down
- Pause button: pause/resume

## Notes
The character is procedural geometry with a code-driven articulated rig, not an externally exported GLB model. The shield pickup protects against one collision for a limited time.
