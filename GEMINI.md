# PSD Text Effect Maker Bybill — Agent Guide

Repository ini khusus untuk memproduksi file **`.psd` Text Effect** 4K headless yang kompatibel dengan **Adobe Photoshop & Photopea** menggunakan runtime **Patchy CLI**.

## 1. Aturan Eksekusi
- **DILARANG compile C++ (`cmake` / `ninja`)** di sesi tugas AI.
- Jalankan skrip `.js` hanya lewat:
  ```bash
  python3 scripts/run_patchy.py scratch/job.js
  ```
  *(Otomatis memasang `fonts/` dan mengunduh runtime Linux portable `linux-latest` jika belum ada.)*
- Hindari inline `python3 -c`, `bash -c`, `eval`, atau chaining shell (`&&` / `;`); gunakan utilitas statis di `scripts/`.

## 2. Skill & Utilitas
- **`Skill/text_effect/SKILL.md`** — Panduan efek teks 3D/stylized memakai native `lfx2` Layer Style + Smart Object 1:1.
- `scripts/text_effect_kit.js` — Toolkit `TEKit` (`addTieredExtrusion`, `addFaceTexturePass`, dll.).
- `scripts/make_comparison.py` — Pembuat gambar perbandingan referensi vs hasil.
- `scripts/pack_output.py` — Pengemas `.zip` *flat root* (`Text Effect_<Judul>.psd` + `Text Effect_<Judul>.jpg` sRGB `300 PPI`, `>= 1.5 MB`).

## 3. Catatan Lisensi
Runtime Patchy berlisensi MIT (Seth A. Robinson); `Skill/` & `scripts/` khusus pemakaian pembeli (lihat `LICENSE`).
