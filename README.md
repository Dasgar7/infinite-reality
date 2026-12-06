# INFINITE REALITY — Next-Generation 3D Driving Cinematic

An endless, automatically generated cinematic driving experience built with Three.js.

This is **not a game**. There are no controls, no HUD interaction, no score.  
It is a continuously running, visually focused 3D road movie.

## Features

- **Procedural infinite road** with chunk streaming
- **Premium hypercar** (detailed GLB model with rolling wheels)
- **Cinematic camera system** that intelligently switches between:
  - Chase
  - Low-angle
  - Side tracking
  - Wide landscape
  - Front approach
  - Aerial / drone
- **Dynamic day / night cycle** with golden hour, blue hour, sunrise & night
- **Physically based sky** (Three.js Sky)
- **Soft shadows, ACES tone mapping, fog atmosphere**
- **Biome variation** (Mountain, Forest, Coastal, Desert, Countryside, Snow, Golden Valley)
- **No user input required** — pure visual experience

## Tech

- Three.js r170
- ES modules + import maps
- Canvas-generated road texture
- Simplex-noise based terrain & road curvature
- GLTF hypercar model (vinish.dev, CC BY 4.0)

## Credits

- Hypercar model by [vinish.dev](https://vinish.dev/free-3d-models/) (CC BY 4.0)
- Built with [Three.js](https://threejs.org/)

## Run locally

Serve the folder with any static server:

```bash
npx serve .
# or
python -m http.server 8080
```

Then open the URL in a modern browser.

## Notes on visual quality

True next-gen photorealism (full ray tracing, ultra-detailed PBR assets, volumetric clouds at cinematic quality) is beyond real-time browser limits today.  
This project prioritizes the *feeling* of a high-end automotive commercial: continuous motion, intelligent camera work, beautiful lighting transitions, and a polished, immersive atmosphere that never ends.
