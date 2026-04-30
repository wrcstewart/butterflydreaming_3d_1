# ButterflyDreaming 3D Visual Module

This repository contains the ButterflyDreaming 3D visual media module prototype.
It demonstrates a BD protocol harness (`index.html`) and a Three.js-based 3D L-system renderer (`visual_3d_module.html`).

## Files

- `index.html` – harness page that simulates the ButterflyDreaming platform.
- `visual_3d_module.html` – 3D visual module receiving BD_INIT messages and rendering a 3D L-system.
- `SPEC_3D.md` – primary specification for the 3D visual module.
- `VISUAL_MODULE_SPEC.md` – reference spec for the original 2D visual module.
- `MUSIC_MODULE_SPEC.md` – reference spec for the music module.
- `visual_index_reference.html` – working 2D harness reference.
- `visual_module_reference.html` – working 2D visual module reference.

## Usage

Open `index.html` in a browser to load the harness and launch the 3D module.
The harness sends BD_INIT messages to the iframe once the module reports `BD_READY`.

## Notes

- All libraries are loaded via CDN.
- No build step is required.
- The 3D module uses Three.js r128 and OrbitControls.
