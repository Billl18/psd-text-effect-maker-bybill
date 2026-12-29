# PSD Text Effect Maker Bybill — Agent Guide

This repository is a **headless PSD Text Effect creation engine (`Patchy CLI`)** with the dedicated technical guide in **`Skill/text_effect/`**, compatible with **Adobe Photoshop and Photopea**.

> **User Prompt Always Wins**:
> Follow user prompt instructions for text content, styling, and delivery whenever provided.

## 1. Execution Rules
1. **NEVER compile C++ (`cmake` / `ninja`) during an agent session.**
2. **NEVER fake a `.psd` using raw Python raster writers (`psd_tools` / `pytoshop`).** Always build real Smart Object PSDs via Patchy; if `run_patchy.py` fails, stop and report the real error.
3. Write `.js` scripts first and execute via the cross-platform wrapper:
   ```bash
   python3 scripts/run_patchy.py scratch/my_job.js
   ```
   *(Automatically configures bundled `fonts/` and fetches prebuilt `linux-latest` binary from this repository on Linux.)*
4. Avoid inline `python3 -c`, `bash -c`, `eval`, or `&&`/`;` command chaining; use the static utilities in `scripts/`.

## 2. Skill (`Skill/text_effect/`)
- `Skill/text_effect/SKILL.md` — Native `lfx2` Layer Style 3D text effects (`scripts/text_effect_kit.js`) + 1:1 Master Smart Object.

## 3. Helper Scripts (`scripts/`) & Engine Capabilities
- `scripts/run_patchy.py`, `scripts/text_effect_kit.js`, `scripts/make_comparison.py`, `scripts/pack_output.py`.
- Supports `TySh` editable text (Photoshop & Photopea), `PlLd`/`SoLd` Smart Objects + `duplicate()`, `4×4` Bezier Warp (`layer.warp`), native `lfx2` styles (`setLayerStyle`), masks, groups, and 34 bundled OFL fonts in `fonts/`.
- See `aturan.md` for engine details.
