# Chromatic Drone

A small installable, offline-first chromatic drone PWA. Includes 12 chromatic pitch buttons, octave doubling, volume, instrument presets (drawbar organ, voice oohs, cello), and a perfect-fourth advance (button or `F`). Space toggles playback.

## Deploy

1. Upload the contents of this folder to a GitHub repository.
2. Enable GitHub Pages (deploy from the branch/root containing `index.html`).
3. Visit the HTTPS Pages URL, then install from your browser menu.

## Soundfont note

Instrument samples are loaded using the `soundfont-player` library and the Musyng Kite soundfont from its configured upstream asset service. The app caches the app shell and successful fetched resources opportunistically. The first instrument load requires connectivity; subsequent loads may work offline depending on browser cache behavior.

## Files

- `index.html`: UI and playback logic
- `manifest.json`: PWA metadata
- `service-worker.js`: cache/offline behavior
- `icons/`: generated app icons
