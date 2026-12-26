# Game assets in 3D

A static website with original game characters, props and motion sets: https://semih-b.github.io/character-set/. The start page has a tab for each, with filters by tag. Tab and filters are kept in the address, so a filtered view can be shared.

The assets were designed, modelled, textured and animated by an AI model (DeepSeek) that writes Blender scripts. These are light web versions: the models as they are, the textures in 1K and 2K instead of 4K.

- `index.html`: start page. `media/`: pictures and short films of the characters.
- `<character>/`, `props/<prop>/`: viewer page, `model.glb`, `labels.bin` (which triangle belongs to which object), `facts.json` (names, parts, numbers), `1k/`, `2k/` and `thumb/` (textures). `props/media/`: pictures and turntables.
- `motions/<set>/`: player page, `model.glb` with the skeleton and all movements, a picture and a clip of every movement.
- No build step and no server code. The viewers use three.js (MIT licence, from jsDelivr) and the Barlow typeface (Open Font License, from Google Fonts).

To look at it on a computer: `python -m http.server` in this folder.
