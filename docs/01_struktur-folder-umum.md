# 📂 Struktur Folder Umum

[← Kembali ke README](../README.md)

Template dasar yang berlaku untuk semua jenis project:

```
📁 [YYYYMMDD]_[nama_project]/
├── 📁 00_pipeline/             # Sistem pipeline (utama): kode, preset, dan konfigurasi otomasi
├── 📁 00_tools/                # LEGACY — utility lama, masih dipakai sistem; akan digantikan 00_pipeline
├── 📁 01_pre_production/       # Berisi konsep, animatic, storyboard, reff, dll
├── 📁 02_production/           # Berisi file shot dan asset
├── 📁 03_post_production/      # Berisi file lighting, comp, vfx, dan editing
├── 📁 04_cgru/                 # Berisi program afanasy untuk renderfarm
├── 📁 05_backup/               # Arsip — versi lama atau file yang sudah tidak aktif
├── 📁 06_promotion/            # Materi promosi: trailer, poster, countdown, behind the scenes
└── 📁 07_software/             # Software pendukung: script, plugin/addon, installer, color management
```

> **Catatan penamaan folder project:** gunakan format `YYYYMMDD` di awal
> untuk memudahkan pengurutan otomatis berdasarkan tanggal mulai.
> Contoh: `20240315_iklan_produk_A`

> **Kode project:** setiap project memiliki kode **3 huruf** yang diambil dari
> nama project utama, dan dipakai sebagai prefix nama file shot.
> Contoh: project *Laut Biru* memakai kode `lbr`. Lihat [Konvensi Penamaan](03_konvensi-penamaan.md).

---

## Keterangan Folder

| Folder | Status | Keterangan |
|--------|--------|------------|
| `00_pipeline` | Utama | Pengganti `00_tools`. Semua pengembangan baru dilakukan di sini |
| `00_tools` | Legacy | Dipertahankan karena masih dipakai sistem saat ini. Jangan dihapus sebelum migrasi ke `00_pipeline` selesai |
| `06_promotion` | Aktif | Tempat materi promosi, termasuk permintaan klien yang mendadak. Lihat [struktur detailnya](02_struktur-folder-blender.md) |
| `07_software` | Aktif | Software pendukung tim: script, plugin/addon, installer, dan color management. Bukan bagian dari `00_pipeline` |

---

## Lihat Juga

- [🎬 Struktur Folder Blender / 3D](02_struktur-folder-blender.md)
- [🏷️ Konvensi Penamaan](03_konvensi-penamaan.md)
