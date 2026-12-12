# Technical Requirements Document (TRD)
## Website SMAIT SMART YBN — "School of Identity"

| | |
|---|---|
| **Penyusun** | Dwi Puji Agustin (NIM 25903460032) |
| **Versi** | 1.0 |
| **Tanggal** | 12 Desember 2026 |
| **Dokumen terkait** | [PRD.md](PRD.md) |
| **URL produksi** | https://website-smait-smart.vercel.app/ |

---

## 1. Tujuan Dokumen

Dokumen ini menjelaskan **bagaimana** kebutuhan pada PRD diwujudkan secara teknis: arsitektur, teknologi, struktur halaman, keamanan, performa, penerapan (*deployment*), dan pengujian.

## 2. Ringkasan Arsitektur

Website dibangun sebagai **situs statis satu halaman (single-page static site)**. Tidak ada server aplikasi maupun basis data; seluruh konten dilayani sebagai berkas statis melalui CDN Vercel.

```
┌────────────┐   HTTPS   ┌──────────────────────┐
│ Pengunjung │ ────────► │ Vercel Edge / CDN     │
│ (browser)  │ ◄──────── │ HTML • CSS • JS • img │
└─────┬──────┘           └──────────▲───────────┘
      │ klik tautan                 │ auto-deploy
      ▼                             │
 WhatsApp • Instagram • YouTube   ┌─┴──────────────┐
 (layanan pihak ketiga)           │ Repository Git │
                                  └────────────────┘
```

**Alasan memilih arsitektur statis:** cakupan v1.0 hanya informasi (lihat PRD bagian 5), sehingga tanpa backend biaya hosting nol, perawatan sederhana, performa tinggi, dan permukaan serangan kecil.

## 3. Tumpukan Teknologi (Tech Stack)

| Lapisan | Teknologi | Alasan |
|---------|-----------|--------|
| Struktur | HTML5 semantik | Mudah dipelihara, ramah SEO |
| Tampilan | Tailwind CSS (via CDN) | Tata letak responsif cepat dengan kelas utilitas |
| Ikon | Lucide Icons | Ikon ringan dan konsisten |
| Interaksi | JavaScript (vanilla) | Menu mobile, *smooth scroll*, lightbox dokumentasi dan flyer |
| Aset | JPG/PDF di folder `image/` | Foto, flyer, dan brosur |
| Hosting | Vercel | Deploy otomatis, HTTPS bawaan, CDN global |
| Kontrol versi | Git + GitHub | Riwayat perubahan dan kolaborasi |
| Editor | Visual Studio Code | Lingkungan pengembangan |

## 4. Struktur Proyek

```
website-smait-smart/
├── index.html            # satu halaman, berisi semua section (Tailwind CDN)
├── js/
│   └── script.js         # menu, scroll, lightbox
└── image/
    ├── logo.png
    ├── hero.jpg
    ├── flyer-ppdb.jpg
    ├── brosur-ppdb-lengkap.pdf
    └── dokumentasi/
        ├── README.md
        └── kegiatan-1.jpg … kegiatan-5.jpg
```


## 5. Rancangan Komponen Halaman

| Section (`id`) | Isi | Komponen |
|----------------|-----|----------|
| `#home` | Hero, judul, dua tombol aksi, foto | Header, hero, CTA |
| `#tentang` | Profil dan kartu nilai S-M-A-R-T | Grid 5 kartu |
| `#program` | 3 program unggulan, kurikulum, ekstrakurikuler | Daftar bernomor, kartu |
| `#fasilitas` | Daftar fasilitas | Tag / chip |
| `#dokumentasi` | 5 foto kegiatan dengan judul | Galeri |
| `#ppdb` | Flyer, alur 4 langkah, tabel biaya, tombol | Daftar berurutan, tabel, modal gambar |
| `#kontak` | WhatsApp, Instagram, YouTube, alamat | Kartu kontak |
| Global | Navbar, tombol ☰ (mobile), tombol WhatsApp mengambang, footer | Navigasi tetap |

## 6. Rancangan Data

Karena situs statis, **tidak ada basis data**. Data PPDB disimpan langsung di HTML. Bila ingin memudahkan pembaruan tahunan, data dapat dipisah ke satu berkas JSON:

```json
{
  "ppdb": {
    "tahunAjaran": "2027/2028",
    "biaya": [
      { "nama": "Wakaf Sarpras",       "nominal": 6000000 },
      { "nama": "Perlengkapan Murid",  "nominal": 1500000 },
      { "nama": "Uang Kegiatan",       "nominal": 2000000 }
    ],
    "sppPerBulan": 500000,
    "totalAwal": 10000000
  },
  "kontak": {
    "whatsapp": "6285881300343",
    "instagram": "smaitsmartybn",
    "youtube": "rqb-tv"
  }
}
```

> Catatan: pada data resmi, total Rp10.000.000 adalah jumlah keempat komponen biaya (termasuk SPP bulan pertama).

## 7. Integrasi Eksternal

| Layanan | Cara integrasi | Kebutuhan PRD |
|---------|----------------|---------------|
| WhatsApp | Tautan `https://wa.me/6285881300343` (*click-to-chat*) | FR-11, FR-12, FR-13 |
| Instagram | Tautan keluar ke profil | FR-12 |
| YouTube | Tautan keluar ke kanal | FR-12 |
| Brosur | Tautan ke berkas PDF statis | FR-10 |

Tidak memakai API berbayar maupun kunci rahasia (*API key*).

## 8. Kebutuhan Non-Fungsional Teknis

### 8.1 Responsif dan Kompatibilitas
- Meta viewport `width=device-width, initial-scale=1.0`
- Pendekatan *mobile-first*; titik henti utama di sekitar 768 px dan 1024 px
- Menu ☰ pada layar kecil
- Peramban target: Chrome, Edge, Firefox, Safari versi terbaru

### 8.2 Performa
- Kompresi gambar (target ≤ 300 KB per foto) dan format modern (WebP) bila memungkinkan
- Atribut `loading="lazy"` untuk gambar di bawah *fold*
- JS vanilla tanpa framework; Tailwind dan Lucide dimuat dari CDN
- Cache dan CDN dari Vercel
- Target: Lighthouse Performance ≥ 90

### 8.3 Keamanan
- HTTPS wajib (disediakan Vercel)
- Tidak ada formulir maupun penyimpanan data pribadi → tidak ada risiko kebocoran data pengunjung
- Tautan keluar memakai `rel="noopener noreferrer"` dengan `target="_blank"`
- Tidak ada rahasia (kunci/token) di repositori
- Header keamanan opsional lewat `vercel.json` (misalnya `X-Content-Type-Options`, `Referrer-Policy`)

### 8.4 Aksesibilitas dan SEO
- Elemen semantik (`header`, `nav`, `main`, `section`, `footer`) dan hierarki judul berurutan
- Teks `alt` pada seluruh gambar
- Kontras warna memadai dan ukuran sentuh tombol cukup besar
- Meta `title`, `description`, dan Open Graph agar tautan tampil rapi saat dibagikan

## 9. Penerapan (Deployment) dan CI/CD

1. Kode disimpan di repositori Git.
2. Repositori terhubung ke proyek Vercel.
3. Setiap `git push` ke cabang `main` memicu **build dan deploy otomatis**.
4. Vercel menyediakan domain `*.vercel.app` dengan sertifikat HTTPS otomatis.
5. Domain khusus sekolah dapat ditambahkan nanti lewat pengaturan domain.

## 10. Pengujian

| Jenis | Cara | Kriteria lulus |
|-------|------|----------------|
| Fungsional | Klik semua menu dan tombol secara manual | Semua tautan benar (FR-02, FR-11, FR-12) |
| Responsif | Chrome DevTools (ponsel, tablet, desktop) + perangkat asli | Tidak ada konten terpotong |
| Performa | Lighthouse | Performance ≥ 90 |
| Aksesibilitas | Lighthouse Accessibility | Skor ≥ 90 |
| Tautan | Cek tautan WhatsApp, Instagram, YouTube, PDF | Tidak ada tautan rusak |
| Lintas peramban | Uji di Chrome, Edge, Firefox | Tampilan konsisten |

## 11. Matriks Keterlacakan PRD → TRD

| Kebutuhan PRD | Solusi teknis (TRD) |
|---------------|---------------------|
| FR-01 Hero + CTA | Section `#home`, tombol berupa tautan anchor (bagian 5) |
| FR-02 Navigasi satu halaman | Navbar dengan anchor `#id` + CSS/JS *smooth scroll* (bagian 5) |
| FR-03 Profil & nilai SMART | Section `#tentang`, grid 5 kartu |
| FR-04 Program, kurikulum, ekskul | Section `#program`, daftar bernomor dan kartu |
| FR-05 Fasilitas | Section `#fasilitas`, komponen chip dengan ikon Lucide |
| FR-06 Galeri dokumentasi | Section `#dokumentasi`, gambar di `image/dokumentasi/` dengan *lazy loading* (bagian 8.2) |
| FR-07 Alur pendaftaran | Section `#ppdb`, daftar berurutan 4 langkah |
| FR-08 Rincian biaya | Tabel biaya di `#ppdb`; opsional data JSON (bagian 6) |
| FR-09 Flyer dapat diperbesar | Lightbox gambar dengan JavaScript |
| FR-10 Brosur PDF | Tautan ke `image/brosur-ppdb-lengkap.pdf` (bagian 7) |
| FR-11 Tombol WhatsApp PPDB | Tautan `wa.me` (bagian 7) |
| FR-12 Kontak | Section `#kontak`, tautan WhatsApp/Instagram/YouTube |
| FR-13 WhatsApp mengambang | Elemen `position: fixed` di kanan bawah |
| NFR-01 Responsif | Viewport meta, kelas responsif Tailwind (bagian 8.1) |
| NFR-02 Performa | Kompresi gambar, lazy loading, CDN (bagian 8.2) |
| NFR-03 Ketersediaan | Hosting Vercel dengan CDN global (bagian 9) |
| NFR-04 Keterbacaan | HTML semantik, `alt`, kontras (bagian 8.4) |
| NFR-05 Keamanan | HTTPS, tanpa penyimpanan data, `rel="noopener"` (bagian 8.3) |
| NFR-06 Pemeliharaan | Struktur berkas sederhana, data dapat dipisah ke JSON (bagian 4 dan 6) |
| NFR-07 Kompatibilitas | HTML/CSS/JS standar, uji lintas peramban (bagian 10) |

## 12. Batasan dan Pengembangan Teknis Lanjutan

| Batasan v1.0 | Rencana v2.0 |
|--------------|--------------|
| Tidak ada formulir online | Formulir PPDB dengan *backend* (misalnya PHP/Node.js) dan basis data MySQL |
| Konten diubah lewat penyuntingan kode | Panel admin atau CMS ringan |
| Tanpa analitik | Menambahkan analitik (misalnya Vercel Analytics) |
| Tidak ada penyimpanan data pendaftar | Tabel `pendaftar`, otentikasi admin, enkripsi data sensitif |

## 13. Risiko Teknis

| Risiko | Mitigasi |
|--------|----------|
| Gambar terlalu besar | Kompresi sebelum unggah |
| Tautan eksternal berubah | Pengecekan tautan berkala |
| Data biaya kedaluwarsa | Perbarui `index.html` atau JSON tiap tahun ajaran |
| Ketergantungan pada layanan Vercel | Kode tetap portabel; dapat dipindah ke hosting statis lain |
