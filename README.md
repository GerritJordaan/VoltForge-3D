# VoltForge 3D – Desktop App

Same calculator as your HTML file, now a real installable app that works fully offline.

## Easiest: run it right now (any OS)
1. Install Node.js (https://nodejs.org, the LTS version).
2. Open a terminal in this folder and run:
   npm install
   npm start

## Make an installer / app file
Run on the OS you want the app for:
   npm run build:win     -> Windows installer + portable .exe (in /dist)
   npm run build:mac     -> macOS .dmg (must be run on a Mac)
   npm run build:linux   -> Linux .AppImage and .deb

## Build all three at once (no Mac/Linux needed)
Upload this folder to a free GitHub repository, open the "Actions" tab,
choose "Build desktop apps" and click "Run workflow". Download the
Windows, Mac and Linux files from the finished run.

## Updating the calculator later
Edit app/index.html (the printer list is the PRINTER_DATABASE section), then rebuild.
Note: unsigned apps show a security warning on first launch (Windows SmartScreen:
"More info" > "Run anyway"; macOS: right-click the app > Open).
