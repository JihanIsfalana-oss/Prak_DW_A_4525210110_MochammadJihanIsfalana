# Laporan Praktikum Pertemuan 2

## Profil Organisasi IMATIKA FT-KMUP

### Identitas

| Keterangan | Isi |
|---|---|
| Nama | Mochammad Jihan Isfalana |
| NPM | 4525210110 |
| Mata kuliah | Praktikum Desain Web A |
| Pertemuan | 2, HTML lanjutan |

### Deskripsi

Proyek ini adalah halaman profil statis IMATIKA FT-KMUP Universitas Pancasila. Halaman memperkenalkan organisasi, program kegiatan, alur pendaftaran, informasi singkat, dan kontak. Praktik yang ditunjukkan meliputi gambar dengan teks alternatif, hyperlink, komentar HTML, atribut elemen, serta unordered list, ordered list, dan description list.

### Struktur proyek

```text
Tugas/
├── css/
│   └── style.css
├── document/
│   └── README.md
├── html/
│   └── index.html
└── images/
    ├── siswa-berorganisasi.jpg
    └── siswa-formal.jpg
```

### Cara menjalankan

Buka [`html/index.html`](../html/index.html) di browser. Halaman ini tidak membutuhkan server atau instalasi tambahan. Gaya halaman dimuat dari [`css/style.css`](../css/style.css).

### Penerapan materi

- Dua gambar organisasi menggunakan atribut `alt` yang menjelaskan isi gambar.
- Navigasi dan tautan kembali ke atas menggunakan anchor internal.
- Tautan Instagram menjadi contoh hyperlink eksternal.
- Tautan email menggunakan skema `mailto:`.
- `ul` digunakan untuk program kegiatan, `ol` untuk alur pendaftaran, dan `dl` untuk informasi singkat.
- Komentar HTML menandai bagian utama dokumen.
- Atribut seperti `id`, `href`, `src`, `alt`, dan `width` digunakan pada elemen yang sesuai.

### Ringkasan perubahan, kendala, dan solusi

Halaman profil ini disusun sebagai latihan HTML lanjutan dengan konteks organisasi mahasiswa IMATIKA FT-KMUP Universitas Pancasila. Isi halaman mencakup pengenalan organisasi, program kegiatan, alur pendaftaran, informasi singkat, dan kontak. Struktur dokumen menggunakan elemen semantik seperti `header`, `nav`, `main`, `section`, dan `footer` agar bagian halaman mudah dikenali. Dua gambar disertai teks alternatif yang menjelaskan konteksnya. Navigasi menggunakan anchor menuju bagian di halaman yang sama, tautan Instagram menjadi contoh alamat eksternal, dan alamat email menggunakan `mailto:`. Jenis list dipilih berdasarkan isi: `ul` untuk kumpulan program, `ol` untuk langkah pendaftaran, dan `dl` untuk pasangan istilah dan keterangan. Salah satu kendala dalam penyesuaian konten adalah contoh awal masih memakai konteks OSIS dan sekolah. Solusinya adalah mengganti isi teks menjadi konteks organisasi mahasiswa tanpa mengubah tujuan latihan. CSS mengatur warna, jarak, ukuran gambar, dan tata letak dasar. Gambar dibatasi lebarnya agar tidak melampaui ruang tampilan. Komentar HTML tetap digunakan sebagai penanda bagian. Halaman ini bersifat statis dan tautan kontak belum terhubung ke sistem pendaftaran organisasi.

### Bukti hasil

Sumber proyek: [`html/index.html`](../html/index.html) dan [`css/style.css`](../css/style.css).

#### Tampilan desktop

![desktop](../images/desktop.png)

#### Tampilan mobile

![mobile](../images/mobile.png)

### Pembagian peran

Tugas dikerjakan secara individu oleh **Mochammad Jihan Isfalana (4525210110)**.

- Analisis materi dan penyusunan konten
- Pembuatan struktur HTML dan penerapan jenis list
- Penyusunan CSS dan penataan gambar
- Dokumentasi proyek
