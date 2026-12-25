# Final Project Pemodelan 3D — Animasi Edukasi Naik MRT

Proyek akhir mata kuliah **Pemodelan 3D** (Departemen Teknik Informatika, Institut Teknologi Sepuluh Nopember).  
**Kategori:** Opsi 2 — Video Animasi 3D (Blender), durasi ≥ 60 detik, gaya **Semi-Realistis Clean**.

## Deskripsi Singkat
Animasi pendek edukatif (*storytelling*) mengenai pengalaman seseorang yang pertama kali naik MRT — mulai dari kesalahan kecil saat *tap-in* dan posisi menunggu di peron, hingga akhirnya memahami aturan keselamatan (antre di belakang garis kuning, antre di sisi samping pintu, mendahulukan penumpang turun, dan memegang *hand strap* saat kereta melaju).

## Struktur Folder
```text
final-project-mrt/
├── assets/
│   ├── environment/   # (Orang 1) peron_modular.blend, tap_in_gate.blend, psd.blend, props_stasiun.blend, interior_mrt.blend, body_mrt.blend, lighting_stasiun.blend
│   └── character/     # (Orang 2) karakter_utama.blend, figuran.blend
├── textures/
│   ├── pbr/           # Tekstur PBR 1K-2K (granit, stainless steel, beton, kain)
│   ├── 2d/            # Kartu MRT, stiker lantai, signage, UI mesin tiket, layar LED
│   └── hdri/          # HDRI indoor station
├── scenes/            # (Orang 2) master_scene.blend (merakit semua aset via File -> Link)
├── audio/             # (Orang 2) SFX & musik latar
├── docs/              # Referensi visual, storyboard, dan materi PPT akhir
├── .gitignore
├── .gitattributes     # Konfigurasi Git LFS untuk file .blend, .wav, .exr, dll.
└── README.md
```

## Pembagian Tugas & Aturan Kerja Paralel (Tim 2 Orang)
File `.blend` bersifat biner sehingga **1 file `.blend` hanya boleh diedit oleh 1 orang**:

| Peran | Folder Hak Edit | Tanggung Jawab |
| :--- | :--- | :--- |
| **Orang 1** *(Environment & Procedural)* | `assets/environment/` | Greybox 3 zona stasiun, modeling *hard-surface* (gate, PSD, mesin tiket, signage/LED, bangku, interior), **Geometry Nodes**, audit/modifikasi model MRT, & *lighting* EEVEE. |
| **Orang 2** *(Karakter, Animasi & Finishing)* | `assets/character/`, `textures/`, `audio/`, `scenes/` | Modeling & **Rigging lengkap (Rigify)** karakter utama + figuran, tekstur 2D, perakitan `master_scene.blend` via `File → Link` + `Library Override`, animasi kamera & objek, *physics/particle*, audio, & render `.mp4`. |

### Aturan Wajib Sebelum `git push`
1. Gunakan **versi Blender yang sama** di kedua laptop (disarankan **Blender 4.2 LTS**).
2. Aktifkan **Relative Paths** (`Edit → Preferences → Save & Load → Relative Paths`).
3. Jangan mengubah nama file `.blend` maupun nama `Collection` utama (`COL_...`) setelah sudah di-*Link* ke `master_scene.blend`.
4. Selalu tekan `Ctrl + A` → **Apply Scale** dan pastikan `Origin` objek bergerak tepat di engsel/porosnya.

## Daftar Pustaka & Kredit Aset Eksternal
*(Lengkapi tabel ini setiap kali menambahkan aset eksternal)*

| Kategori | Nama Aset | Kreator / Sumber | Lisensi | Link |
| :--- | :--- | :--- | :--- | :--- |
| Model 3D | Transperth A-series 90s Electric Passenger Train (base MRT) | JoTrain The Aussie (`@Jotrain`) / Sketchfab | Free Standard | https://sketchfab.com/3d-models/transperth-a-series-90s-electric-passenger-train-2be42ce40ccd4fc0bfcf1eee2fa0ce43 |
| Tekstur PBR | *(isi)* | *(isi)* | CC0 | *(isi)* |
| Audio / SFX | *(isi)* | *(isi)* | *(isi)* | *(isi)* |
