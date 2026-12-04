# MOST WANTED — Underground Car Builder

A mobile-first car-modding game in a single HTML file. Pick paint, rims, body kits, stance, scenes and neon underglow, then render your build with AI and compare it before/after.

## Features
- Cash + REP progression with levels and rarity-tiered parts (Common → Legendary)
- Live build stats (Style, Aero, Stance, Heat) and an S+ to D build rating
- Daily jobs, login streak bonus and Blacklist rival respect
- Garage-door render reveal, level-up ceremonies, synthesized sound FX and haptics
- 3 save bays and a shareable build card
- Progress saved in the browser (localStorage)
- Installable on your phone's home screen (PWA), with offline support via `sw.js`

## Running it
Open `index.html` in a browser, or enable GitHub Pages on this repo.

**Free mode (default, no key, no cost):** upload a photo, tap your car's paint once, and paint, stance, underglow and scene are applied on your phone. Without a photo, the app makes free AI concept renders via Pollinations.ai.

**Optional Gemini mode:** tap the FREE chip and paste your own Gemini key for photo-real edits including rims and body kits (paid per render on your Google account).

AI renders use the Gemini image API. Inside Gemini Canvas the key is supplied automatically; elsewhere, set `apiKey` in the script (don't commit a real key to a public repo). Without a key the app falls back to an offline demo render.
