# Pixel

Interactive web experience about how images break into data and pixels.

## Core interaction
- Cursor-driven local pixel magnifier
- Smooth feathered transition between clear and pixelated areas
- Scroll to change global pixel size
- Click to lock pixelated regions

## Pixel Lab
- Upload image to enter Pixel Lab
- Pixel size slider
- Region brush for selective pixelation
- Before/after toggle
- Magnifier on/off
- Creative modes:
  - Surveillance
  - Government
  - Retro
  - Forensics

## Run locally
```bash
open index.html
```
or
```bash
python3 -m http.server 4173
# open http://localhost:4173
```

## Files
- `index.html` — full app
- `public/index.html` — deploy copy
- `vercel.json` — static deploy config
