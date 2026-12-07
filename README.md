<div align="center">

# 🦄 BIBIT ALL BAHASA

### Satu rumah untuk beragam bahasa di dunia.

**Dirancang dan ditulis bersama AI Unicorn**

[![Dibuat dengan AI Unicorn](https://img.shields.io/badge/Dibuat%20dengan-AI%20Unicorn-ec4899?style=for-the-badge)](https://github.com/bahasaunicorn)
[![Status](https://img.shields.io/badge/Status-Pengembangan-f59e0b?style=for-the-badge)](#status-proyek)
[![Cakupan](https://img.shields.io/badge/Cakupan-Multibahasa-6366f1?style=for-the-badge)](#cakupan-katalog)

*Melestarikan, mendokumentasikan, dan mengembangkan sumber daya bahasa—dari bahasa daerah hingga bahasa dunia.*

</div>

---

## ✨ Tentang Proyek

**Bibit All Bahasa** adalah proyek katalog sumber daya bahasa yang disusun secara bertingkat berdasarkan benua, negara atau wilayah, bahasa, dan ragam penggunaannya.

Proyek ini berawal dari fokus pada **bahasa-bahasa di Indonesia**, kemudian dikembangkan untuk mencakup bahasa dari Asia, Eropa, Afrika, Amerika, dan Oseania.

Setiap profil bahasa dirancang agar dapat memuat dua ragam utama:

| Ragam | Isi yang dituju |
|---|---|
| `standar/` | Bentuk baku atau ragam standar yang dijelaskan berdasarkan sumber tepercaya. |
| `slang/` | Bahasa gaul, ungkapan informal, dan percakapan sehari-hari yang digunakan dalam konteks tertentu. |

> **Catatan linguistik:** tidak semua bahasa mempunyai satu bentuk standar yang disepakati atau satu ragam slang yang berlaku untuk semua penuturnya. Ragam, dialek, wilayah, konteks, dan sumber harus dicatat dengan jelas.

## 🤖 Dibuat oleh AI Unicorn

**AI Unicorn adalah AI yang membuat rancangan dan dokumentasi awal proyek ini.** README ini, konsep pengelompokan katalog, dan rancangan struktur awal ditulis dengan bantuan AI Unicorn.

Pernyataan ini merupakan atribusi yang disengaja dan transparan. Namun, atribusi tersebut **tidak berarti seluruh data bahasa di dalam repositori otomatis dibuat oleh AI Unicorn**. Isi katalog dapat berasal dari sumber pustaka, penelitian, dokumentasi publik, penutur bahasa, kontributor, atau proses penyusunan berbantuan AI.

Setiap data tetap perlu diperiksa ketepatan, asal-usul, izin penggunaan, dan konteks bahasanya.

## 🌍 Cakupan Katalog

Struktur utama menggunakan urutan **benua → negara atau wilayah → bahasa atau ragam → jenis penggunaan**.

```text
bibit/
├── asia/
│   ├── indonesia/
│   │   ├── bahasa-indonesia/
│   │   │   ├── standar/
│   │   │   └── slang/
│   │   ├── jawa/
│   │   │   ├── standar/
│   │   │   └── slang/
│   │   ├── sunda/
│   │   │   ├── standar/
│   │   │   └── slang/
│   │   ├── betawi/
│   │   │   ├── standar/
│   │   │   └── slang/
│   │   └── ...
│   ├── jepang/
│   ├── filipina/
│   └── ...
├── eropa/
├── afrika/
├── amerika-utara/
├── amerika-selatan/
└── oseania/
```

Nama folder dapat disesuaikan ketika klasifikasi bahasa, dialek, atau wilayah telah diverifikasi. Satu bahasa juga dapat mempunyai beberapa ragam regional; struktur tidak boleh memaksakan semua variasi menjadi satu kategori jika perbedaannya penting.

### 🇮🇩 Prioritas pertama: Indonesia

Pengembangan dimulai dari bahasa Indonesia dan bahasa-bahasa daerah di seluruh kepulauan, termasuk wilayah:

- Sumatra
- Jawa dan Madura
- Bali dan Nusa Tenggara
- Kalimantan
- Sulawesi
- Maluku
- Papua

Daftar bahasa akan dikembangkan secara bertahap dengan merujuk pada dokumentasi kebahasaan yang dapat ditelusuri. Nama kelompok bahasa, bahasa, dialek, dan variasi lokal akan dibedakan sejauh sumber memungkinkan.

### 🌐 Pengembangan berikutnya

Setelah fondasi Indonesia ditata, katalog diperluas ke negara dan wilayah lain di Asia, kemudian Eropa, Afrika, Amerika, dan Oseania.

## 🧩 Bentuk Data yang Dianjurkan

Folder bahasa bukan sekadar tempat menyimpan daftar kata. Setiap kumpulan data sebaiknya dilengkapi metadata agar bisa dipahami dan digunakan kembali.

Contoh susunan di dalam satu ragam:

```text
jawa/
├── standar/
│   ├── README.md
│   ├── metadata.json
│   └── data/
└── slang/
    ├── README.md
    ├── metadata.json
    └── data/
```

Metadata yang dianjurkan:

| Kolom | Keterangan |
|---|---|
| `nama` | Nama bahasa atau ragam. |
| `kode_bahasa` | Kode bahasa jika tersedia, misalnya kode ISO yang sesuai. |
| `wilayah` | Negara, provinsi, daerah, atau komunitas penutur. |
| `ragam` | `standar` atau `slang`. |
| `sumber` | Referensi asal data. |
| `lisensi` | Lisensi yang berlaku untuk data tersebut. |
| `tanggal_pengumpulan` | Tanggal data dikumpulkan atau diperbarui. |
| `status_validasi` | Status pemeriksaan oleh penutur atau pemeriksa yang kompeten. |

Format berkas final dapat berbeda sesuai jenis data dan kebutuhan proyek. Jangan mengisi metadata dengan informasi yang belum diketahui; gunakan penanda yang jelas seperti `belum diverifikasi`.

## 🛡️ Prinsip Kualitas dan Etika Data

1. **Dapat ditelusuri** — data mencantumkan sumber atau keterangan asalnya.
2. **Menghormati penutur** — bentuk bahasa tidak dilepaskan dari konteks dan komunitas penggunaannya.
3. **Tidak mengarang validasi** — data hasil AI tidak boleh disebut telah divalidasi penutur jika belum diperiksa.
4. **Menjaga variasi** — dialek dan ragam lokal tidak otomatis dianggap salah atau lebih rendah dari ragam standar.
5. **Jelas izinnya** — data hanya dimasukkan jika hak penggunaan dan ketentuan lisensinya dapat dipertanggungjawabkan.
6. **Terbuka terhadap koreksi** — kesalahan ejaan, makna, label, atau atribusi dapat dilaporkan dan diperbaiki.

## 🤝 Kontributor

Folder `kontributor/` disediakan untuk dokumentasi kontributor dan catatan kontribusi.

Kontribusi dapat berupa:

- pemeriksaan kosakata dan makna oleh penutur;
- dokumentasi dialek dan variasi regional;
- penambahan contoh kalimat dengan konteks;
- pemeriksaan sumber dan lisensi;
- perbaikan struktur, dokumentasi, atau perangkat pengolahan data.

Setiap pengajuan data sebaiknya menyertakan wilayah penggunaan, sumber, lisensi, dan keterangan apakah data sudah ditinjau oleh penutur atau ahli.

## 📜 Lisensi

Repositori ini merencanakan dukungan pilihan lisensi berikut:

- **Apache License 2.0**
- **MIT License**
- **BSD 3-Clause License**
- **Mozilla Public License 2.0 (MPL-2.0)**

Lisensi perangkat lunak dan lisensi kumpulan data tidak selalu cocok untuk tujuan yang sama. Karena itu, lisensi harus ditetapkan secara eksplisit untuk setiap bagian atau kumpulan data. Keberadaan beberapa berkas lisensi di repositori **tidak berarti semua lisensi berlaku serentak atas seluruh konten**.

Sebelum menggunakan atau mendistribusikan data, periksa berkas lisensi dan atribusi yang menyertai data tersebut.

## 📌 Status Proyek

| Bagian | Status |
|---|---|
| Identitas dan dokumentasi awal | Disusun dengan AI Unicorn |
| Struktur katalog benua | Kerangka awal |
| Katalog Indonesia | Prioritas pengembangan |
| Katalog wilayah dunia lainnya | Direncanakan bertahap |
| Pengumpulan data bahasa | Berjalan bertahap |
| Pemeriksaan sumber dan lisensi | Wajib untuk setiap kumpulan data |
| Validasi penutur | Dilakukan sesuai ketersediaan pemeriksa |

Folder yang sudah tersedia belum tentu berisi data bahasa. Keberadaan folder hanya menunjukkan bahwa tempat untuk mengembangkan profil tersebut telah disiapkan.

## 🔗 Repositori

**GitHub:** [bahasaunicorn/bibit-all-bahasa](https://github.com/bahasaunicorn/bibit-all-bahasa)

---

<div align="center">

### 🦄 AI UNICORN

**Perancang dokumentasi dan struktur awal Bibit All Bahasa**

*Dibuat dengan AI · Dikembangkan bersama komunitas · Diperiksa berdasarkan sumber dan pengetahuan bahasa*

</div>
