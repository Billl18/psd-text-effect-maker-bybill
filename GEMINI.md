# PSD Text Effect Maker Bybill — Workspace Guide

Repository ini adalah **Mesin Pembuat `.psd` Text Effect Headless (`Patchy CLI`) + Skill Text Effect (`Skill/text_effect/`)** yang kompatibel penuh dengan **Adobe Photoshop dan Photopea**.

> **Prinsip Fleksibilitas (`User Prompt Always Wins`)**:
> Folder **`Skill/text_effect/`** berisi panduan teknik utama untuk membuat Text Effect `.psd`. Pengguna atau prompt tugas bebas menyesuaikan teks, warna, atau alur pengiriman sesuai instruksi.

---

## 1. Menjalankan Mesin (Jangan Compile C++ di Sesi Tugas!)
- **DILARANG meng-compile C++ (`cmake` / `ninja`)** di tengah sesi tugas AI.
- **DILARANG membuat `.psd` raster manual pakai Python/`psd_tools`/`pytoshop`** jika gagal — berhenti dan laporkan error aslinya.
- Tulis skrip `.js` terlebih dahulu lalu jalankan via wrapper lintas-platform:
  ```bash
  python3 scripts/run_patchy.py scratch/my_job.js
  ```
  *(Pada Linux, wrapper otomatis menginstall font `fonts/` dan mengunduh binary prebuilt `linux-latest` dari repo ini jika belum ada; pada Windows gunakan `python scripts/run_patchy.py ...`.)*
- Untuk skrip terjadwal/otomatis, hindari inline `python3 -c`, `bash -c`, `eval`, atau chaining shell (`&&` / `;`); panggil skrip statis di `scripts/`.

---

## 2. Skill (`Skill/text_effect/`)
- **`Skill/text_effect/SKILL.md`** — Teknik efek teks 3D/stylized memakai native Layer Style (`lfx2` via `scripts/text_effect_kit.js`) + Smart Object 1:1.

---

## 3. Script Utilitas Mesin (`scripts/`)
- `scripts/run_patchy.py <script.js>` — Eksekutor headless Patchy CLI (`Windows` & `Linux`).
- `scripts/text_effect_kit.js` — Toolkit modular `TEKit` berbasis `lfx2`.
- `scripts/make_comparison.py --ref <ref> --result <res> --out <cmp.png>` — Pembuat gambar perbandingan 1 frame (opsional).
- `scripts/pack_output.py <folder_output>` — Pengemas `.zip` *flat root* (`<stem>.psd` + JPEG preview siap marketplace) + cek integritas Smart Object PSD (`lnk2` wajib ada!).

---

## 4. Font & Kompatibilitas
- Engine mendukung Native Editable Text (`TySh` fix untuk Photoshop & Photopea), Smart Object (`doc.addSmartObject` + `duplicate()`), Preset Warp & `4×4` Bezier Mesh Warp (`layer.warp`, `layer.getWarp`), Layer Styles (`lfx2`), Layer Mask, Vector Shape, & Fill Layer.
- Bundel 34 font OFL di `fonts/` (`Montserrat`, `Orbitron`, `Caveat Brush`, `Faster One`, `Fruktur`, `Knewave`, `Leckerli One`, `Oi`, `Permanent Marker`, `Press Start 2P`, `Rubik Glitch`) otomatis tersedia di container Linux; cek `fc-list` bila butuh font sistem lain.
- Lihat `aturan.md` untuk detail teknis kapabilitas engine dan `LICENSE` untuk batasan lisensi.
