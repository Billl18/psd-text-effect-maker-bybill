# PSD Text Effect Maker Bybill

Toolkit pembuat file **`.psd` Text Effect 3D/stylized editable** secara otomatis & headless (kompatibel **Adobe Photoshop & Photopea**) — berbasis **native `lfx2` Layer Styles**, **Smart Object 1:1**, dan **34 font OFL**.

## Fitur Utama
- **Native Photoshop Layer Styles (`lfx2`)** via toolkit `scripts/text_effect_kit.js` (`TEKit`).
- **3D bertingkat (`TEKit.addTieredExtrusion`)** + pass tekstur muka huruf (`addFaceTexturePass`).
- **Resolusi 4K** (`3840×2160`, `2160×3840`, atau `3840×3840`) dengan Smart Object 1:1.
- **Editable Native Text (`TySh`)** untuk Photoshop & Photopea + `linkGroup` otomatis.
- **Packaging flat ZIP siap marketplace** (`pack_output.py`: `.psd` + JPEG sRGB `300 PPI`, `>= 1.5 MB`).

## Cara Pakai Cepat

### Linux / Gemini Web App / VPS
```bash
git clone https://github.com/Billl18/psd-text-effect-maker-bybill.git
cd psd-text-effect-maker-bybill
python3 scripts/run_patchy.py scratch/job.js
```
`scripts/run_patchy.py` otomatis memasang 34 font di `fonts/` dan mengunduh runtime portable `linux-latest` tanpa perlu compile C++.

### Windows (Lokal)
1. Siapkan `patchy.exe` di `bin/patchy.exe` atau atur env `PATCHY_BIN` ke lokasi executable.
2. Jalankan: `python scripts/run_patchy.py scratch/job.js`

## Struktur Folder
- `Skill/text_effect/SKILL.md` — Panduan teknis utama pembuatan Text Effect PSD.
- `scripts/` — `run_patchy.py`, `setup_linux.sh`, `text_effect_kit.js`, `make_comparison.py`, `pack_output.py`.
- `fonts/` — 34 font open-source (OFL).

## Transparansi & Lisensi
> **Disclaimer:** fondasi runtime **Patchy** bersifat **open-source (MIT)** dan dapat dirakit sendiri dari sumber terbuka. Paket ini bernilai pada **kurasi Skill Text Effect teruji, toolkit `TEKit`, packaging siap marketplace, panduan, dan prompt workflow**.

Lihat [`LICENSE`](LICENSE) dan [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Pembeli bebas memakai untuk produksi komersial/klien & ngulik pribadi, **dilarang memperjualbelikan ulang atau membagikan ulang** paket `Skill/`, `scripts/`, panduan, dan prompt-nya.
