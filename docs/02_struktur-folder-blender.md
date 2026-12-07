# 🎬 Struktur Folder Project Blender / 3D

[← Kembali ke README](../README.md)

Perluasan dari template umum, khusus untuk project berbasis Blender.

---

## Daftar Isi

- [Struktur Lengkap](#struktur-lengkap)
- [Detail Folder Shot](#detail-folder-shot)
- [Detail Folder Asset](#detail-folder-asset)
- [Catatan Penting](#catatan-penting)

---

## Struktur Lengkap

```
📁 [YYYYMMDD]_[nama_project]/
├── 📁 00_pipeline/                     # Sistem pipeline (utama)
│   ├── 📁 app/
│   ├── 📁 Commands/
│   ├── 📁 Presets/
│   ├── 📁 history/
│   ├── 📁 locks/
│   └── 📄 pipeline.yaml                # Konfigurasi pipeline
│
├── 📁 00_tools/                        # LEGACY — masih dipakai sistem, akan digantikan 00_pipeline
│   ├── 📁 00_csv/
│   ├── 📁 01_preset_script/
│   │   └── 📁 zeroxe-conf              # config untuk Zeroxe
│   │       └── 📁 builder              # builder untuk Zeroxe
│   └── 📁 02_preset_script/
│
├── 📁 01_pre_production/
│   ├── 📁 00_RND/                      # Riset dan eksperimen
│   ├── 📁 01_animatic/
│   ├── 📁 02_audio/
│   ├── 📁 03_storyboard/
│   └── 📁 04_story/
│
├── 📁 02_production/
│   ├── 📁 01_asset/
│   │   ├── 📁 00_library_asset/        # Berisi file .blend yang bisa di reuse untuk tim asset
│   │   │   ├── 📁 00_Materials/
│   │   │   ├── 📁 01_Textures/
│   │   │   ├── 📁 03_Models/
│   │   │   └── 📁 04_cached/
│   │   ├── 📁 01_char/                 # Berisi file .blend character
│   │   │   └── 📁 c-[nama_character]/
│   │   ├── 📁 02_prop/                 # Berisi file .blend prop
│   │   │   └── 📁 p-[nama_prop]/
│   │   ├── 📁 03_set/                  # Berisi file .blend set
│   │   │   └── 📁 s-[nama_set]/
│   │   ├── 📁 04_vehicle/              # Berisi file .blend vehicle
│   │   │   └── 📁 v-[nama_vehicle]/
│   │   ├── 📁 05_matte/                # Berisi file image untuk lighting dan background
│   │   │   ├── 📁 mattepainting
│   │   │   └── 📁 skydome
│   │   └── 📁 06_crowd/                # Berisi aset crowd, dikelompokkan per episode
│   │       └── 📁 ep101/
│   ├── 📁 02_layout/
│   │   ├── 📁 ep101/
│   │   └── 📁 ep.../
│   ├── 📁 03_blocking/
│   │   ├── 📁 ep101/
│   │   └── 📁 ep.../
│   └── 📁 04_animation/
│       ├── 📁 00_anim_library/         # Library animasi yang bisa dipakai ulang
│       ├── 📁 ep101/
│       └── 📁 ep.../
│
├── 📁 03_post_production/
│   ├── 📁 00_REF/                      # Referensi sementara untuk tim lighting (light mood)
│   ├── 📁 01_lighting/
│   │   ├── 📁 00_preset_lighting/
│   │   ├── 📁 ep101/
│   │   └── 📁 ep.../
│   ├── 📁 02_compositing/
│   │   ├── 📁 00_preset_comp/
│   │   ├── 📁 ep101/
│   │   └── 📁 ep.../
│   ├── 📁 03_vfx/
│   │   ├── 📁 00_library_vfx/
│   │   ├── 📁 ep101/
│   │   └── 📁 ep.../
│   └── 📁 04_editing/
│       ├── 📁 00_sound_library/
│       │   ├── 📁 amb/             # Berisi file audio ambient sound
│       │   ├── 📁 music/           # Berisi file audio music
│       │   ├── 📁 sfx/             # Berisi file audio sfx
│       │   └── 📁 vo/              # Berisi file audio untuk VO
│       ├── 📁 01_title/
│       ├── 📁 02_credit_title/
│       ├── 📁 03_subtitle/
│       ├── 📁 04_projects/
│       │   ├── 📁 ep101/
│       │   └── 📁 ep.../
│       ├── 📁 05_exports/
│       └── 📁 06_proxy/            # Cache proxy untuk editing
│
├── 📁 04_cgru/                         # Program afanasy untuk renderfarm
│   ├── 📁 scripts/
│   ├── 📁 service/
│   └── 📁 ...                          # Komponen afanasy lainnya
│
├── 📁 05_backup/
│
├── 📁 06_promotion/                    # Materi promosi
│   ├── 📁 01_trailer/
│   ├── 📁 02_poster/
│   ├── 📁 03_countdown/
│   ├── 📁 04_bts/                      # Behind the scenes
│   └── 📁 05_social_media/
│
└── 📁 07_software/                     # Software pendukung tim
    ├── 📁 scripts/
    ├── 📁 addons/                      # Plugin / addon
    ├── 📁 installer/                   # Installer software untuk tim (misalnya editing)
    └── 📁 colormanagement/
```

---

## Detail Folder Shot

Berlaku untuk folder: `02_layout`, `03_blocking`, `04_animation`, `01_lighting`, `02_compositing`.

```
📁 ep101/
└── 📁 ep101_sq01/
    └── 📁 ep101_sq01_sh0010/
        ├── 📁 progress/
        │   ├── abc_ep101_sq01_sh0010_lay_v001.blend
        │   ├── abc_ep101_sq01_sh0010_lay_v002.blend
        │   └── abc_ep101_sq01_sh0010_lay_v003.blend   # Progress file shot
        └── abc_ep101_sq01_sh0010_lay.blend            # Main file shot
```

> Untuk type shot lain, ganti bagian `_lay_` menjadi `_blk_`, `_anm_`, `_lgt_`, atau `_comp_`.
> Bagian awal (`abc`) adalah kode project 3 huruf.

---

## Detail Folder Asset

Setiap asset memiliki folder sendiri berisi main file, folder `progress/`, dan folder `textures/`.

```
📁 01_asset/
├── 📁 01_char/
│   └── 📁 c-dara/
│       ├── 📁 progress/
│       │   ├── c-dara_v001.blend
│       │   └── c-dara_v002.blend       # Progress file Asset
│       ├── 📁 textures/                # Texture milik asset
│       └── c-dara.blend                # Main file Asset
├── 📁 02_prop/
│   └── 📁 p-obor/
│       ├── 📁 progress/
│       ├── 📁 textures/
│       └── p-obor.blend                # Main file Asset
├── 📁 03_set/
│   └── 📁 s-rumah_kakek/
│       ├── 📁 progress/
│       ├── 📁 textures/
│       └── s-rumah_kakek.blend         # Main file Asset
├── 📁 04_vehicle/
│   └── 📁 v-mobil_taxi/
│       ├── 📁 progress/
│       ├── 📁 textures/
│       └── v-mobil_taxi.blend          # Main file Asset
├── 📁 05_matte/
│   ├── 📁 mattepainting
│   └── 📁 skydome
└── 📁 06_crowd/
    └── 📁 ep101/
```

---

## Detail Folder Promosi

Untuk materi di luar alur produksi utama, termasuk permintaan klien yang mendadak.

```
📁 06_promotion/
├── 📁 01_trailer/
├── 📁 02_poster/
├── 📁 03_countdown/
├── 📁 04_bts/                  # Rekaman behind the scenes
└── 📁 05_social_media/
```


---

## Catatan Penting

> ⚠️ **Main file harus selalu steril dan bersih.**
>
> File main (yang ada langsung di dalam folder, bukan di dalam `progress/`) adalah file yang akan di-*link* oleh divisi lain (asset maupun file animasi). Jaga agar file ini tidak memiliki data sisa, error, atau perubahan yang belum siap — agar tidak mengganggu alur pipeline divisi lain.

> ℹ️ **`00_tools` adalah folder legacy.** Pengembangan baru dilakukan di `00_pipeline`.
> Jangan menghapus `00_tools` sebelum seluruh sistem berpindah.

---

## Lihat Juga

- [📂 Struktur Folder Umum](01_struktur-folder-umum.md)
- [🏷️ Konvensi Penamaan](03_konvensi-penamaan.md)
