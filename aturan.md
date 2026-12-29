# Panduan Teknis Workspace PSD Text Effect Maker Bybill

> Dokumen ini menjelaskan struktur folder, utilitas skrip, dan kemampuan API mesin **Patchy CLI**. Semua aturan workflow, penamaan file, atau integrasi penyimpanan ditentukan sepenuhnya oleh prompt pengguna.

## 1. Struktur Folder
- `bin/` — Tempat binary Linux prebuilt (`bin/patchy/AppRun`, otomatis diunduh oleh `scripts/setup_linux.sh` dari GitHub Releases `linux-latest` repo ini).
- `fonts/` — Bundel 34 font OFL (`Montserrat`, `Orbitron`, `Caveat Brush`, `Faster One`, `Fruktur`, `Knewave`, `Leckerli One`, `Oi`, `Permanent Marker`, `Press Start 2P`, `Rubik Glitch`). Otomatis dipasang ke fontconfig Linux lewat `scripts/run_patchy.py`.
- `scripts/` — Runner & helper statis:
  - `run_patchy.py` — Runner headless lintas-platform (`Windows` & `Linux`).
  - `text_effect_kit.js` — Toolkit `TEKit` berbasis native `lfx2` Layer Styles.
  - `make_comparison.py` — Penggabung gambar perbandingan 1 frame (opsional).
  - `pack_output.py` — Pengemas `.zip` *flat root* (`<stem>.psd` + JPEG preview siap marketplace) + cek integritas Smart Object PSD.
- `Skill/text_effect/SKILL.md` — Skill teknis utama Text Effect PSD.
- `assets/`, `scratch/`, `output/` — Folder kerja lokal bawaan.

## 2. Kapabilitas Engine & Kompatibilitas
- **Target Utama**: **Adobe Photoshop** & **Photopea**.
- Mendukung `TySh` editable text, `PlLd`/`SoLd` Smart Object + `duplicate()`, `linkGroup`, `layer.transform({ quad })`, `layer.warp` (`4×4` Bezier 16 titik), `layer.setLayerStyle` (`lfx2`), `fillOpacity`, blend modes lengkap, Layer Mask, Vector Shape, & Fill Layer.
- Disarankan menamai layer/group secara deskriptif (Bahasa Inggris direkomendasikan untuk kompatibilitas lintas software) dan selalu merender preview `.png` untuk verifikasi visual sebelum menyerahkan `.psd` final.
