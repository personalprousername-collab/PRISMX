# PrismX Studio

An original browser-based image editor starter built with React, TypeScript, and HTML Canvas.

## Features
- Import an image from your device
- Brush drawing with adjustable size and color
- Add text, rectangles, and circles
- Layer list with selection, visibility toggles, and deletion
- Undo and redo for canvas edits
- Zoom controls
- Export the canvas as PNG
- Responsive dark studio interface

## Run locally
1. Install Node.js 20 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

## Build
Run `npm run build`. The production site is generated in `dist/`.

## Deploy on Render
Create a **Static Site** connected to this repository:
- Build command: `npm install && npm run build`
- Publish directory: `dist`

## Notes
This is an original PrismX implementation, not a copy of Photopea. The initial version uses a single canvas surface; layer entries are an organizational UI and do not yet provide independent non-destructive pixel compositing. Browser storage persistence and PSD import/export are not included in this starter.