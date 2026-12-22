# Gritty Streets Scene

This folder adds a small React + TypeScript scene (canvas-based) and placeholder SVG assets that evoke gritty streets and back-alley fights.

Files added

- src/components/GrittyStreetsScene.tsx
- src/components/GrittyStreetsScene.css
- src/assets/backgrounds/gritty-street.svg
- src/assets/sprites/fighter-left.svg
- src/assets/sprites/fighter-right.svg
- src/types/svg.d.ts
- package.json
- tsconfig.json

## Component setup

This repository contains a reusable React scene component, not a complete
standalone game: it has no application entry point (`index.html` or
`src/main.tsx`). Install its dependencies from the repository root:

```sh
npm install
```

Import the scene into a React + Vite host project's entry point:

```tsx
import React from 'react'
import { createRoot } from 'react-dom/client'
import GrittyStreetsScene from './components/GrittyStreetsScene'

createRoot(document.getElementById('root')!).render(<GrittyStreetsScene />)
```

Run and build the host project from that project's root:

```sh
npm run dev
npm run build
```

## Notes

- SVGs are imported as strings (default Vite behavior). The canvas code creates Image objects from the SVG URLs.
- If your host project already has a `package.json` or `tsconfig.json`, merge the relevant dependencies and settings as needed.
