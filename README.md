# Final Project Pemodelan 3D — Animasi Edukasi Naik MRT Jakarta

Proyek akhir mata kuliah **Pemodelan 3D** (Departemen Teknik Informatika, Institut Teknologi Sepuluh Nopember).  
**Kategori:** Opsi 2 — Video Animasi 3D (Blender 5.2.2 LTS, EEVEE + AgX), durasi ≥ 60 detik (~68 detik), gaya **Semi-Realistis Clean**.

## Anggota Tim
- **Shabrina Sarayati** (`@shabyynaa`) — Environment, Hard-Surface Modeling, Modifikasi Livery MRT, Procedural Modeling (Geometry Nodes +10%), Assembly Layout, & PPT Akhir
- **Tuti Purwaningsih** — Character Modeling, Rigging Lengkap (Rigify +10%), Lighting Final, Animasi 4 Babak, Audio, & Render Final `.mp4`

## Deskripsi Singkat
Animasi pendek edukatif (*storytelling* 4 babak) berjudul **"Pertama Kali Naik MRT Jakarta"** — menceritakan pengalaman seorang penumpang pemula mulai dari kesalahan kecil saat *tap-in* gerbang dan posisi menunggu di peron, hingga akhirnya memahami 4 aturan utama naik MRT Jakarta:
1. Cek jalur gerbang (**Panah Hijau** vs **Silang Merah**) & siapkan kartu MRT / BNI TapCash.
2. Antre rapi di samping pintu & di belakang **garis kuning pengaman** (ubik taktil).
3. **Dahulukan penumpang turun** dengan mengosongkan area **Segitiga Hijau** di depan pintu PSD.
4. **Berpegangan erat** pada *handgrip* saat pintu menutup dan kereta melaju di terowongan.

## Struktur Folder Aktual
```text
final-project-mrt/
├── assets/
│   ├── environment/
│   │   ├── body_mrt.blend        # Kereta MRT Jakarta Ratangga (modifikasi & reskin 2K)
│   │   ├── tap_in_gate.blend     # 5 Gerbang Tap-In, 5 Pedestal JakLingko, 4 pasang flap
│   │   ├── psd.blend             # Platform Screen Door full-height + 4 pasang pintu geser
│   │   ├── peron_modular.blend   # Peron 2 zona, concourse, TVM, LED, & 4 sistem Geometry Nodes (+10%)
│   │   └── kartu_mrt.blend       # Kartu 3D MRT Jakarta × BNI TapCash (portrait ISO ID-1)
│   └── character/
│       ├── karakter_utama.blend         # Mesh karakter utama asli buatan Tuti
│       ├── karakter_utama_rigged.blend  # Karakter utama dengan Rigify lengkap (+10%, 222 bone)
│       └── figuran_penumpang.blend      # 2 figuran penumpang MRT ter-rigging Rigify
├── textures/
│   └── 2d/                              # Stiker gate, PSD, antrean lantai, LED, TVM, Kartu MRT, Opening & End Card
├── scenes/
│   ├── layoutfinal.blend                # Scene integrasi environment (File → Link, Relative Paths)
│   └── animasi_final.blend              # Scene animasi lengkap 4 babak, 10 kamera, & lighting EEVEE
├── audio/
│   └── soundtrack_mrt_final.wav         # Musik latar + SFX MRT stereo (68,5 detik)
├── docs/                         # Render pratinjau, wireframe, & screenshot Geometry Nodes untuk PPT
├── .gitignore
├── .gitattributes                # Konfigurasi Git LFS untuk file .blend, .wav, .exr, dll.
└── README.md
```

## Fitur Bonus Penilaian (+10%)
1. **Procedural Modeling (Geometry Nodes)** di `assets/environment/peron_modular.blend` (koleksi `MOD_Sources` → `Mesh Line → Instance on Points`, parameter `Count` & `Offset` terbuka di Modifier):
   - `GN_Tactile_Peron`: 166 ubin kuning taktil 3D sepanjang 50 m.
   - `GN_Pilar_Peron`: 5 pilar kotak hitam-putih-hitam berjarak 10,75 m.
   - `GN_Lampu_PSD` & `GN_Lampu_Tengah`: 20 lampu LED plafon (2 jalur).
   - `GN_Lampu_Terowongan`: 7 lampu terowongan untuk efek kecepatan Babak 4.
2. **Rigging Karakter Lengkap (Rigify)** pada `assets/character/karakter_utama_rigged.blend` & `figuran_penumpang.blend` (**222 bone** resmi Blender Rigify, kontrol IK kaki & FK lengan, siap animasi di `scenes/animasi_final.blend`).

## Aturan Kerja Paralel & Git LFS
1. Gunakan versi Blender yang sama di kedua perangkat (**Blender 5.2.2 LTS**).
2. Pastikan **Relative Paths** aktif (`Edit → Preferences → Save & Load → Relative Paths`).
3. 1 file `.blend` hanya diedit oleh 1 penanggung jawab agar tidak terjadi konflik file biner di Git LFS.
4. Jangan ubah nama `Collection` utama (`COL_MRT`, `COL_TapInGate`, `COL_PSD`, `COL_Peron`, `COL_KartuMRT`, `COL_KarakterUtama`) agar tautan di `scenes/layoutfinal.blend` tetap sinkron.
5. Gunakan **Library Override** di scene animasi untuk menganimasikan pintu PSD, flap gerbang, kereta, dan rig karakter tanpa merusak file master.

## Daftar Pustaka & Kredit Aset Eksternal

| Kategori | Nama Aset / Sumber | Kreator / Penerbit | Lisensi | Keterangan |
| :--- | :--- | :--- | :--- | :--- |
| Model 3D (Base) | *Transperth A-series 90s Electric Passenger Train* | JoTrain The Aussie (`@Jotrain`) / Sketchfab | Free Standard | Dimodifikasi penuh pada shader EEVEE, normal/ORM, & reskin 2K menjadi MRT Jakarta Ratangga (`body_mrt.blend`) |
| Referensi Visual | *MRT Jakarta 3D Model* & Dokumentasi Stasiun MRT | VenomizerX (Sketchfab), PT MRT Jakarta, Wikimedia Commons | Referensi | Referensi proporsi eksterior kereta, gerbang tap-in, PSD, & stiker peron |
| Perangkat Lunak | *Blender 5.2 LTS Reference Manual* | Blender Foundation | GPL / Open Source | Dokumentasi Geometry Nodes, Rigify, EEVEE, & Library Overrides (`docs.blender.org`) |
| Tekstur PBR | Surface Materials & PBR References | ambientCG & Poly Haven | CC0 1.0 | Referensi material permukaan (`ambientcg.com`, `polyhaven.com`) |
| Audio / SFX | Station Ambient, Door & Beep SFX | SFXMint & Freesound | CC0 / Royalty-Free | Efek suara untuk tahap akhir video animasi (`sfxmint.com`, `freesound.org`) |
