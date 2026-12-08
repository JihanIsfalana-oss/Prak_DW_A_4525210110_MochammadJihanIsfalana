# Laporan Praktikum Pertemuan 4

## Portofolio Mahasiswa dengan CSS Eksternal

### Identitas

| Keterangan | Isi |
|---|---|
| Nama | Mochammad Jihan Isfalana |
| NPM | 4525210110 |
| Mata kuliah | Praktikum Desain Web A |
| Pertemuan | 4, CSS eksternal dan layout responsif |

### Deskripsi

Proyek ini adalah halaman portofolio mahasiswa yang dibuat dengan HTML dan CSS eksternal. Konten terdiri dari header navigasi, hero, tentang saya, tiga kartu proyek, kontak, dan footer. Halaman menerapkan box model, class, ID, Flexbox, efek hover, header sticky, serta media query.

### Struktur proyek

```text
pertemuan4/
├── css/
│   └── style.css
├── dokumentasi/
│   └── README.md
├── images/
│   ├── Apple 2026 MacBook Pro Laptop with Apple M5 Pro chip.jpg
│   ├── hasil.png
│   ├── hasil1.png
│   ├── iPhone 13 pro max.jpg
│   └── lenovo.jpg
└── index.html
```

### Cara menjalankan

Buka [`index.html`](../index.html) di browser. File tersebut memuat stylesheet eksternal [`css/style.css`](../css/style.css). Tidak diperlukan proses build.

### Penerapan materi

- File CSS ditautkan secara eksternal dari HTML.
- Class yang dapat digunakan kembali mencakup `.container` dan `.section`.
- ID digunakan sebagai tujuan navigasi antarbagian.
- Box model diterapkan pada kartu proyek, termasuk `padding`, `border`, dan `box-sizing`.
- Flexbox mengatur header, hero, navigasi, dan kumpulan kartu proyek.
- Header menggunakan `position: sticky`.
- Tombol dan kartu proyek memiliki efek hover.
- Media query `max-width: 768px` mengubah susunan header, hero, dan kartu untuk layar lebih kecil.

### Catatan perubahan, kendala, dan solusi

Portofolio disusun menjadi beberapa bagian yang dapat dijangkau melalui tautan navigasi. Layout desktop menggunakan Flexbox untuk menyusun teks hero berdampingan dengan gambar serta menempatkan kartu proyek dalam baris yang dapat membungkus. Pada lebar layar maksimal 768 piksel, header dan hero beralih ke susunan vertikal, sedangkan kartu proyek menggunakan lebar penuh. Pengaturan tersebut menangani ruang horizontal yang lebih terbatas pada layar kecil. Gaya tombol dan kartu memberikan umpan balik visual saat pointer diarahkan ke elemen. Tidak ada proses pengiriman formulir atau interaksi JavaScript pada proyek ini. File gambar yang ada digunakan untuk gambar hero dan kartu proyek.

### Hasil tampilan

#### Desktop

![Tampilan portofolio desktop](../images/hasil.png)

#### Tampilan responsif yang tersedia

![Tampilan responsif dari dokumentasi proyek](../images/hasil1.png)

#### Mobile

![mobile preview](../images/mobile.png)

### Bukti source code

- [HTML](../index.html)
- [CSS](../css/style.css)
