# Character set in 3D

A static website with 14 original game characters. The start page shows all of them. Every character has its own page with a 3D viewer: turn, zoom, play the movements, switch between finished look, clay and the single texture maps, show the wireframe and the skeleton, hide parts.

The characters were designed, modelled, textured and animated by an AI model (DeepSeek) that writes Blender scripts. These are light web versions: the models as they are, the textures in 1K and 2K instead of 4K.

- `index.html`: start page. `media/`: pictures and short films.
- `<character>/`: viewer page, `model.glb`, `labels.bin` (which triangle belongs to which object), `facts.json` (names, parts, numbers), `1k/`, `2k/` and `thumb/` (textures).
- No build step and no server code. The viewer uses three.js (MIT licence, from jsDelivr) and the Barlow typeface (Open Font License, from Google Fonts).

To look at it on a computer: `python -m http.server` in this folder.
