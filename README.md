# Ashen Banner — Ember Vale Tactics

An original turn-based tactics game in the browser: four heroes cross three
maps of the burning Ember Vale, ending with Vex, the Ash Warlord.

- Grid movement with terrain costs; forest grants defense, hills extend range,
  meltwater and broken walls block the way, bridges cross the water.
- Units with distinct moves and ranges (knight, archer, mage, healing cleric),
  an initiative turn-order rail, damage previews with counterattack maths,
  and an enemy AI that advances, seeks cover and finishes wounded heroes.
- Mouse and keyboard (arrows/ASD cursor, Enter select, Tab next hero,
  E end turn, W wait, R restart). Win, lose and next-chapter flow included.
- No network requests, no libraries: plain canvas and ES modules under `game/`.

Play: serve `game/` with any static server and open `index.html`.

Hand in (make.fun): `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.

MIT licensed. All names, art and maps are original to this entry.
