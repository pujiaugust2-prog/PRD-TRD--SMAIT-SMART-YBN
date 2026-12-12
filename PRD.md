# Product Requirements Document (PRD)
## Website SMAIT SMART YBN — "School of Identity"

| | |
|---|---|
| **Penyusun** | Dwi Puji Agustin (NIM 25903460032) |
| **Versi** | 1.0 |
| **Tanggal** | 12 Desember 2026 |
| **Status** | Rilis (sudah live) |
| **Produk** | https://website-smait-smart.vercel.app/ |
| **Dokumen terkait** | [TRD.md](TRD.md) |

---

## 1. Ringkasan Produk

Website resmi SMAIT SMART YBN berupa *landing page* satu halaman yang memperkenalkan sekolah, program unggulan, fasilitas, dokumentasi kegiatan, dan **informasi PPDB 2027/2028**, serta menyediakan jalur kontak langsung ke sekolah (WhatsApp, Instagram, YouTube).

## 2. Latar Belakang dan Masalah

SMAIT SMART YBN (Curug, Bogor Barat) adalah sekolah Islam yang memadukan akademik, pembinaan Al-Qur'an, dan pengembangan potensi diri. Masalah yang dihadapi:

| # | Masalah | Dampak |
|---|---------|--------|
| M1 | Informasi sekolah tersebar (brosur, flyer, media sosial) dan tidak seragam | Calon orang tua kesulitan mendapat gambaran utuh tentang sekolah |
| M2 | Informasi PPDB (alur, biaya, kontak) harus ditanyakan satu per satu | Panitia berulang menjawab pertanyaan yang sama; calon pendaftar ragu |
| M3 | Tidak ada satu "rumah digital" resmi yang bisa dibagikan lewat tautan | Citra dan kredibilitas sekolah kurang terbangun secara daring |
| M4 | Identitas sekolah (nilai SMART, kurikulum khas) sulit disampaikan lewat flyer | Keunggulan sekolah kurang tersampaikan |

## 3. Tujuan dan Indikator Keberhasilan

| Tujuan | Indikator (KPI) | Target awal |
|--------|-----------------|-------------|
| G1. Menyediakan sumber informasi resmi sekolah dalam satu tautan | Seluruh bagian utama (profil, program, fasilitas, PPDB, kontak) tersedia | 100% bagian tampil |
| G2. Mengurangi pertanyaan berulang soal PPDB | Alur dan rincian biaya terbaca langsung di halaman | Biaya dan alur tampil lengkap |
| G3. Memudahkan calon pendaftar menghubungi sekolah | Klik tombol WhatsApp PPDB | Dipantau bertahap |
| G4. Pengalaman nyaman di ponsel | Tampilan responsif, waktu muat cepat | Skor Lighthouse ≥ 90 (performa) |

## 4. Pengguna dan Persona

| Persona | Deskripsi | Kebutuhan utama |
|---------|-----------|-----------------|
| **Orang tua calon siswa** (utama) | Usia 30–50 th, mayoritas membuka lewat ponsel | Memahami keunggulan sekolah, biaya, dan cara daftar |
| **Calon siswa** | Lulusan SMP/MTs | Melihat suasana, kegiatan, dan fasilitas |
| **Panitia PPDB / admin sekolah** | Pengelola informasi | Memperbarui info PPDB tanpa membuat ulang materi |
| **Masyarakat umum / alumni** | Pengunjung lain | Mengenal sekolah dan menemukan kontaknya |

## 5. Cakupan (Scope)

### 5.1 Dalam cakupan (In Scope)
- Halaman beranda (hero) dengan pesan utama dan tombol aksi
- Profil sekolah dan nilai **SMART** (Sholih, Mulia, Analitis, Responsif, Tangguh)
- Program unggulan, desain kurikulum, dan ekstrakurikuler
- Daftar fasilitas sekolah
- Galeri dokumentasi kegiatan
- Informasi PPDB 2027/2028: flyer, alur pendaftaran, rincian biaya, brosur PDF
- Kontak: WhatsApp, Instagram, YouTube, alamat
- Navigasi satu halaman dan tampilan responsif

### 5.2 Di luar cakupan (Out of Scope, versi 1.0)
- Formulir pendaftaran online dan penyimpanan data pendaftar
- Login / dashboard admin dan CMS
- Pembayaran online
- Portal akademik siswa atau orang tua
- Blog atau berita dinamis

## 6. Kebutuhan Fungsional

| ID | Kebutuhan | Prioritas | Menjawab |
|----|-----------|-----------|----------|
| FR-01 | Menampilkan hero berisi judul, deskripsi singkat, dan tombol "Kenali Sekolah" serta "Informasi PPDB" | Must | M3, M4 |
| FR-02 | Menyediakan menu navigasi (Home, Tentang, Program, Fasilitas, Dokumentasi, PPDB, Hubungi Kami) yang menggulir ke bagian terkait | Must | M1 |
| FR-03 | Menampilkan profil sekolah dan lima nilai SMART | Must | M4 |
| FR-04 | Menampilkan tiga program unggulan, desain kurikulum (Khas YBN, Takhassus Qur'an, Nasional, Khas JSIT), dan ekstrakurikuler | Must | M1, M4 |
| FR-05 | Menampilkan daftar fasilitas sekolah | Should | M1 |
| FR-06 | Menampilkan galeri dokumentasi kegiatan beserta judul dan kategorinya | Should | M3 |
| FR-07 | Menampilkan alur pendaftaran 4 langkah | Must | M2 |
| FR-08 | Menampilkan rincian biaya dan total | Must | M2 |
| FR-09 | Menampilkan flyer PPDB yang dapat diperbesar | Should | M2 |
| FR-10 | Menyediakan tautan unduh brosur lengkap (PDF) | Should | M2 |
| FR-11 | Menyediakan tombol WhatsApp PPDB (mengarah ke chat sekolah) | Must | M2 |
| FR-12 | Menampilkan kontak: WhatsApp, Instagram, YouTube, alamat | Must | M1, M3 |
| FR-13 | Menyediakan tombol WhatsApp mengambang agar kontak selalu terjangkau | Could | M2 |

## 7. Kebutuhan Non-Fungsional

| ID | Kategori | Kebutuhan |
|----|----------|-----------|
| NFR-01 | Responsif | Tampil baik di ponsel, tablet, dan desktop (*mobile-first*) |
| NFR-02 | Performa | Halaman muat cepat; gambar dioptimalkan |
| NFR-03 | Ketersediaan | Dapat diakses 24/7 lewat HTTPS |
| NFR-04 | Keterbacaan | Kontras warna memadai, ukuran huruf nyaman, teks alternatif pada gambar |
| NFR-05 | Keamanan | Tidak menyimpan data pribadi pengunjung; seluruh tautan memakai HTTPS |
| NFR-06 | Pemeliharaan | Konten dapat diubah oleh pengelola yang memahami HTML dasar |
| NFR-07 | Kompatibilitas | Berjalan di peramban modern (Chrome, Edge, Firefox, Safari) |

## 8. User Story

| ID | Sebagai... | Saya ingin... | Agar... | Kebutuhan |
|----|-----------|---------------|---------|-----------|
| US-01 | Orang tua | melihat profil dan nilai sekolah | yakin sekolah sesuai harapan | FR-03 |
| US-02 | Orang tua | melihat rincian biaya | bisa menyiapkan anggaran | FR-08 |
| US-03 | Orang tua | mengetahui alur pendaftaran | tahu langkah yang harus ditempuh | FR-07 |
| US-04 | Orang tua | langsung chat WhatsApp panitia | pertanyaan terjawab cepat | FR-11, FR-13 |
| US-05 | Calon siswa | melihat dokumentasi kegiatan | membayangkan kehidupan di sekolah | FR-06 |
| US-06 | Panitia | membagikan satu tautan resmi | tidak perlu mengirim banyak berkas | FR-01–FR-12 |
| US-07 | Pengunjung | mengunduh brosur lengkap | membaca detail secara luring | FR-10 |

## 9. Alur Pengguna Utama (PPDB)

```
Buka website → Baca profil & program → Menuju bagian PPDB
   → Lihat alur & biaya → (Opsional) unduh brosur
   → Klik "Tanya PPDB via WhatsApp" → Lanjut proses di luar website
      (isi formulir, observasi & wawancara, pengumuman, daftar ulang)
```

## 10. Asumsi, Batasan, dan Risiko

| Jenis | Uraian |
|-------|--------|
| Asumsi | Pendaftaran dan komunikasi lanjutan dilakukan lewat WhatsApp dan tahapan di luar website |
| Batasan | Website statis tanpa basis data; konten diubah dengan menyunting berkas dan menerbitkan ulang |
| Risiko R1 | Informasi biaya atau tahun PPDB kedaluwarsa → perlu jadwal pembaruan tiap tahun ajaran |
| Risiko R2 | Ukuran gambar besar memperlambat muat → kompresi gambar |
| Risiko R3 | Tautan WhatsApp/sosial media berubah → verifikasi tautan berkala |

## 11. Rencana Pengembangan Lanjutan (Roadmap)

| Fase | Fitur |
|------|-------|
| v1.0 (sekarang) | Landing page informatif dan PPDB berbasis info + WhatsApp |
| v1.1 | Penyempurnaan SEO, galeri lebih lengkap, penghitung kunjungan |
| v2.0 | Formulir PPDB online dengan basis data dan dashboard panitia |

## 12. Kriteria Penerimaan (Acceptance Criteria)

- [ ] Semua menu navigasi mengarah ke bagian yang benar
- [ ] Rincian biaya dan total (Rp10.000.000) tampil sesuai data resmi
- [ ] Tombol WhatsApp membuka chat dengan nomor sekolah
- [ ] Brosur PDF dapat diunduh
- [ ] Tampilan rapi di layar ponsel dan desktop
- [ ] Situs dapat diakses publik lewat HTTPS
