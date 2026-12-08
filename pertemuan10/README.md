# Laporan Praktikum Pertemuan 10

## Profil UMKM Selaras Coffee dengan Bootstrap

### Identitas

| Keterangan | Isi |
|---|---|
| Nama | Mochammad Jihan Isfalana |
| NPM | 4525210110 |
| Mata kuliah | Praktikum Desain Web A |
| Pertemuan | 10, Bootstrap dan desain responsif |

### Deskripsi

Proyek ini adalah halaman profil satu halaman untuk Selaras Coffee. Konten memperkenalkan brand dan produk, menampilkan promo, cerita usaha, formulir kontak, serta informasi footer. Bootstrap dipakai bersama stylesheet khusus untuk menerapkan identitas visual kopi lokal.

### Struktur proyek

```text
pertemuan10/
├── selaras-coffee/
│   ├── css/
│   │   └── style.css
│   ├── images/
│   └── index.html
├── Contoh 1/
├── Contoh 2/
├── quiz/
└── README.md
```

Laporan ini membahas proyek utama di folder `selaras-coffee`.

### Cara menjalankan

Buka [`selaras-coffee/index.html`](selaras-coffee/index.html) di browser. Halaman memuat Bootstrap CSS, Bootstrap Icons, font Google, gambar Unsplash, dan Bootstrap Bundle melalui CDN. Koneksi internet diperlukan agar aset eksternal dan komponen interaktif Bootstrap dapat dimuat.

### Komponen dan materi yang diterapkan

- Navbar responsif dengan menu yang dapat diciutkan pada layar kecil.
- Hero dengan pengenalan Selaras Coffee dan tautan menuju bagian produk serta cerita.
- Tiga kartu produk.
- Alert promo yang dapat ditutup.
- Modal promo dan modal detail produk.
- Form kontak dengan field nama, email, dan pesan.
- Footer dengan informasi brand dan tautan sosial.
- Variabel CSS khusus pada `:root` untuk warna brand dan garis.
- Grid, utility class Bootstrap, dan media query untuk penyesuaian layout pada layar lebih kecil.
- Bootstrap Bundle JavaScript untuk interaksi navbar, alert, dan modal.

### Catatan implementasi, kendala, dan solusi

Bootstrap menyediakan grid dan komponen dasar, sementara [`selaras-coffee/css/style.css`](selaras-coffee/css/style.css) mengatur warna, tipografi, bentuk tombol, kartu, dan detail tampilan sesuai brand. Variabel CSS di `:root` membantu menjaga warna utama tetap konsisten. Breakpoint Bootstrap dan media query tambahan menyesuaikan hero, kartu promo, serta beberapa elemen pada layar yang lebih kecil. Interaksi modal detail produk menggunakan atribut `data-product` dan JavaScript untuk menampilkan nama produk yang dipilih. Form kontak hanya mencegah submit bawaan, mengosongkan field, lalu menampilkan pesan sukses di halaman. Form tersebut belum mengirim data ke server. Gambar dan font berasal dari layanan eksternal, sehingga tampilan asetnya bergantung pada koneksi internet.

### Pengujian responsif

Periksa halaman pada ukuran telepon, tablet, dan laptop. Sesuaikan ukuran viewport di browser developer tools, lalu ganti placeholder berikut dengan tangkapan layar hasil pengujian.

#### Mobile

![mobile preview](./selaras-coffee/images/mobile.png)
![mobile preview](./selaras-coffee/images/modal-alert-mobile.png)

#### Tablet

![tablet preview](./selaras-coffee/images/tablet.png)
![tablet preview](./selaras-coffee/images/modal-alert-tablet.png)

#### Desktop

![desktop preview](./selaras-coffee/images/desktop.png)
![desktop preview](./selaras-coffee/images/modal-alert-desktop.png)

### Bukti source code

- [HTML Selaras Coffee](selaras-coffee/index.html)
- [CSS Selaras Coffee](selaras-coffee/css/style.css)