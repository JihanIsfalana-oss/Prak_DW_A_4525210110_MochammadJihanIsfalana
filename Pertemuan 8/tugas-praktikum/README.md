# Laporan Praktikum Pertemuan 8

## Formulir Pendaftaran Green Impact

### Identitas

| Keterangan | Isi |
|---|---|
| Nama | Mochammad Jihan Isfalana |
| NIM | 4525210110 |
| Program studi | Teknik Informatika |
| Mata kuliah | Praktikum Desain Web |
| Kelas | A, Lab AI |
| Pertemuan | 8, HTML Form Lanjutan |

### Deskripsi

Proyek ini merupakan halaman pendaftaran relawan untuk kegiatan Bakti Masyarakat dan Gerakan Peduli Lingkungan. Form dibuat dengan HTML5 dan CSS3. Isinya mencakup informasi pribadi, pilihan divisi dan keahlian, motivasi, serta persetujuan komitmen.

### Struktur proyek

```text
tugas-praktikum/
├── css/
│   └── style.css
├── images/
│   ├── desktop-1.png
│   ├── desktop-2.png
│   ├── mobile-1.png
│   ├── mobile-2.png
│   └── mobile-3.png
├── index.html
└── README.md
```

### Cara menjalankan

Buka [`index.html`](index.html) di browser. Tampilan halaman menggunakan [`css/style.css`](css/style.css). Proyek ini merupakan antarmuka front-end statis dan tidak memerlukan proses build.

### Elemen form dan validasi

| Field | Elemen HTML | Aturan pada source |
|---|---|---|
| Nama lengkap | `input type="text"` | `required`, minimal 3 dan maksimal 80 karakter |
| Nomor telepon | `input type="tel"` | `required`, pola `08` diikuti 8 sampai 11 digit |
| Domisili | `select` | `required`, opsi awal tidak dapat dipilih |
| Divisi relawan | `input type="radio"` | Satu pilihan wajib dipilih |
| Keahlian | `input type="checkbox"` | Pilihan opsional dan dapat lebih dari satu |
| Motivasi | `textarea` | `required`, minimal 20 dan maksimal 500 karakter |
| Persetujuan komitmen | `input type="checkbox"` | `required` |

Form menerapkan lebih dari empat aturan validasi HTML5 melalui `required`, `minlength`, `maxlength`, dan `pattern`. Checkbox keahlian bersifat opsional, sedangkan checkbox persetujuan wajib dicentang.

### Skenario uji input tidak valid

Setiap skenario diuji dengan mengisi field lain menggunakan nilai yang valid, lalu menekan tombol **Kirim Pendaftaran**. Hasil aktual berikut diamati di browser. Pengiriman ditahan oleh validasi HTML5 pada field yang diuji.

| No. | Field | Input uji | Hasil yang diharapkan | Hasil aktual |
|---|---|---|---|---|
| 1 | Nama | Kosong | Pengiriman ditolak karena field wajib | Sesuai. Browser menahan pengiriman karena `required` |
| 2 | Nama | `Al` | Pengiriman ditolak karena panjang kurang dari 3 karakter | Sesuai. Browser menahan pengiriman karena `minlength` |
| 3 | Nomor telepon | `08123abc` | Pengiriman ditolak karena format tidak sesuai | Sesuai. Browser menahan pengiriman karena `pattern` |
| 4 | Domisili | Tidak memilih wilayah | Pengiriman ditolak karena field wajib | Sesuai. Browser menahan pengiriman karena `required` |
| 5 | Motivasi | `Saya ingin ikut` | Pengiriman ditolak karena panjang kurang dari 20 karakter | Sesuai. Browser menahan pengiriman karena `minlength` |

### Validasi yang tetap diperlukan di server

Validasi HTML5 membantu pengguna, tetapi dapat dilewati atau dimanipulasi. Jika form dihubungkan ke backend, server tetap harus memeriksa field wajib, panjang dan format input, serta memastikan nilai divisi dan domisili termasuk pilihan yang diizinkan. Server juga perlu memvalidasi persetujuan, menangani teks motivasi dengan aman, dan menerapkan batas ukuran request serta perlindungan spam. Saat ini form merupakan antarmuka front-end dan tidak menyimpan data pendaftaran.

### Catatan perubahan, kendala, dan solusi

Form dibagi menjadi bagian informasi pribadi, kontribusi relawan, motivasi, dan persetujuan agar alur pengisian mudah diikuti. Atribut validasi HTML5 diterapkan langsung pada field yang memerlukannya. Pengujian menunjukkan browser menahan pengiriman saat nilai tidak memenuhi aturan. Layout responsif pada CSS membantu menjaga form tetap terbaca di layar yang lebih kecil.

### Bukti tampilan yang tersedia

Gambar berikut merupakan dokumentasi tampilan umum yang sudah ada di folder `images`.

#### Tampilan mobile

![Tampilan formulir mobile 1](images/mobile-1.png)

![Tampilan formulir mobile 2](images/mobile-2.png)

![Tampilan formulir mobile 3](images/mobile-3.png)

#### Tampilan desktop

![Tampilan formulir desktop 1](images/desktop-1.png)

![Tampilan formulir desktop 2](images/desktop-2.png)

### Bukti tangkapan layar pengujian

Tambahkan tangkapan layar hasil browser untuk setiap skenario uji. Ganti placeholder dengan gambar setelah bukti tersedia.

1. **Nama kosong:** placeholder tangkapan layar pesan validasi field nama.
![Tampilan formulir invalid 1](images/nama-kosong.png)
---
2. **Nama kurang dari 3 karakter:** placeholder tangkapan layar pesan validasi panjang nama.
![Tampilan formulir invalid 2](images/nama-invalid.png)
---
3. **Nomor telepon tidak sesuai pola:** placeholder tangkapan layar pesan validasi nomor telepon.
![Tampilan formulir invalid 3](images/pola-nomor-invalid.png)
---
4. **Domisili tidak dipilih:** placeholder tangkapan layar pesan validasi pilihan domisili.
![Tampilan formulir invalid 1](images/domisili-kosong.png)
---
5. **Motivasi kurang dari 20 karakter:** placeholder tangkapan layar pesan validasi motivasi.
![Tampilan formulir invalid 1](images/motivasi-invalid.png)
---

### Kesimpulan

Proyek ini menyajikan formulir pendaftaran relawan Green Impact dengan beberapa jenis input HTML, validasi HTML5, dan layout responsif.

© Laporan praktikum Desain Web, Pertemuan 8, Kelas A, Lab AI.
