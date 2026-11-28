# ZONO Events — 3D Sound-Reactive Website

An immersive one-page website for a DJ and event-production brand. Visitors scroll through a WebGL world split into five zones, each with its own 3D scene, lighting and sound.

## Zones

1. **Speaker**: intro
2. **DJ**: the DJ booth
3. **Crowd**: the dance floor
4. **Lasers**: the light show
5. **Contact**: booking and contact

## Features

- Scroll-driven camera path through the scene (GSAP)
- Sound playback (Howler)
- Post-processing effects via `@react-three/postprocessing`
- Preloader and error boundary so a WebGL failure never shows a blank page
- 3D bundles are code-split, so the first paint stays fast
- Global UI state with Zustand

## Tech stack

React 19 · Vite · Three.js · React Three Fiber · Drei · GSAP · Framer Motion · Howler · Zustand · Tailwind CSS

## Run locally

```bash
cd app
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in app/dist
```

## Project structure

```
app/
  public/models/        3D models
  src/scene/camera/     scroll camera rig
  src/scene/zones/      Zone1Speaker … Zone5Contact
  src/scene/effects/    post-processing
  src/components/       preloader, error boundary, UI overlay
  src/store/            Zustand store
```

## Deploy

`netlify.toml` is included. Netlify builds from `app/` and publishes `app/dist` on Node 20.
