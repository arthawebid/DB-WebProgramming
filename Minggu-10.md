# Pertemuan 10: Dasbor WordPress, Instalasi Tema, dan Identitas Website

**Capaian Pembelajaran Pertemuan (Sub-CPMK):**
Mahasiswa mampu mengoperasikan Dasbor WordPress (*wp-admin*) sebagai pusat kendali operasional situs bisnis, memilih serta memasang tema (*template*) yang responsif dan ringan, serta mengonfigurasi identitas visual merek (*brand identity*) sesuai standar tata kelola web profesional.

---

## 1. Anatomi Dasbor WordPress (*Pusat Kendali Website*)

Dasbor WordPress (`[domain.com/wp-admin](https://domain.com/wp-admin)`) adalah ruang kendali (*back-end*) tempat pengelola bisnis mengatur seluruh aspek konten, tampilan, fungsionalitas, dan hak akses tim tanpa perlu menyentuh kode server secara langsung.
![title](https://wordpress.org/documentation/files/2018/10/administrations_screen_4.9.4_with_note.jpg)

### Tiga Zona Utama Dasbor

1. **Toolbar (Admin Bar — Bagian Atas):** Bilah pintasan cepat yang tetap muncul saat admin meninjau halaman depan (*front-end*). Berisi tautan cepat untuk beralih antara tampilan dasbor dan situs publik, indikator pembaruan sistem, notifikasi komentar, tombol `+ New` (tambah konten cepat), serta pengaturan profil akun di pojok kanan atas.
2. **Menu Navigasi Utama (Sidebar Kiri):** Pusat kendali seluruh modul sistem:
* **Dashboard:** Ringkasan aktivitas situs, status kesehatan sistem (*Site Health*), dan pembaruan inti.
* **Posts (Pos):** Manajemen artikel berita, blog edukasi, dan siaran pers (*press release*) yang bersifat kronologis.
* **Media:** Pustaka aset digital terpusat (gambar produk, infografis, dokumen PDF katalog).
* **Pages (Laman):** Manajemen halaman statis utama bisnis (Beranda, Tentang Kami, Layanan, Kontak, Kebijakan Privasi).
* **Comments (Komentar):** Moderasi interaksi dan ulasan pengunjung untuk menjaga reputasi merek.
* **Appearance (Tampilan):** Pengaturan tema (*Themes*), kustomisasi visual (*Customize* / *Editor*), menu navigasi, dan *widget*.
* **Plugins:** Manajemen modul tambahan untuk memperluas fitur bisnis.
* **Users (Pengguna):** Manajemen akun tim beserta pembagian peran (*User Roles*).
* **Settings (Pengaturan):** Konfigurasi teknis global (URL, zona waktu, format tanggal, dan struktur tautan permanen).


3. **Area Kerja (*Work Area* — Bagian Tengah):** Ruang dinamis yang menampilkan formulir input, tabel data, atau widget ringkasan sesuai menu yang sedang dipilih.

### Tata Kelola Hak Akses Tim (*User Roles*) dalam Bisnis Digital

Untuk mencegah kesalahan operasional atau kebocoran data, pengelola bisnis wajib menerapkan prinsip hak akses minimum (*least privilege*):

| Peran (*Role*) | Wewenang Utama | Posisi Ideal dalam Tim Bisnis |
| --- | --- | --- |
| **Administrator** | Kendali penuh (instalasi tema/plugin, hapus pengguna, ubah kode/pengaturan inti). | Kepala IT / Lead Web Developer |
| **Editor** | Menerbitkan, menyunting, dan menghapus seluruh artikel/halaman milik siapa pun. | Manajer Konten / Pemimpin Redaksi |
| **Author** | Menulis, menyunting, dan menerbitkan artikel miliknya sendiri. | Staf Pemasaran Konten (*Content Writer*) |
| **Contributor** | Menulis dan menyunting draf artikel sendiri, tetapi tidak bisa menerbitkan tanpa persetujuan Editor. | Penulis Lepas (*Freelancer*) / Mahasiswa Magang |
| **Subscriber** | Hanya dapat mengelola profil pribadi dan membaca konten terbatas. | Pelanggan Terdaftar / Anggota Komunitas |

---

## 2. Pemilihan dan Instalasi Tema (*Template*) Bisnis

Dalam konteks bisnis digital, tema bukan sekadar dekorasi visual, melainkan fondasi pengalaman pengguna (*User Experience*), kecepatan muat halaman (*Core Web Vitals*), dan kesiapan optimasi mesin pencari (*SEO-ready*).

![title](https://i0.wp.com/wordpress.org/support/files/2019/01/themes-screen.png)
### Kriteria Seleksi Tema Standar Industri

1. **Ringan dan Cepat (*Lightweight*):** Hindari tema yang membebani peramban dengan skrip animasi berlebihan. Tema modern seperti **Astra**, **GeneratePress**, **Kadence**, atau **Hello Elementor** memiliki ukuran kode di bawah 50 KB sehingga mempercepat waktu muat halaman (*loading speed*).
2. **Responsif (*Mobile-First Design*):** Lebih dari 70% transaksi dan pencarian bisnis di Indonesia berasal dari perangkat seluler. Pastikan tata letak tema beradaptasi otomatis pada layar ponsel, tablet, dan desktop.
3. **Kompatibilitas Ekosistem:** Mendukung penuh *page builder* populer (seperti Elementor atau Gutenberg) serta plugin niaga elektronik (WooCommerce).
4. **Pembaruan Rutin (*Active Maintenance*):** Periksa tanggal pembaruan terakhir (*Last Updated*) pada direktori resmi WordPress; pastikan tema diperbarui dalam 6 bulan terakhir untuk menutup celah keamanan.

### Panduan Praktikum: Instalasi Tema

Terdapat dua metode pemasangan tema pada WordPress:

#### Metode A: Instalasi Langsung dari Direktori Resmi WordPress

1. Masuk ke dasbor `wp-admin`, arahkan kursor ke menu **Appearance > Themes**.
2. Klik tombol **Add New Theme** di bagian atas layar.
3. Ketik nama tema target pada kolom pencarian di kanan atas (contoh: `Astra` atau `Kadence`).
4. Arahkan kursor ke kartu tema yang muncul, klik **Install**, tunggu proses pengunduhan selesai, lalu klik **Activate**.
5. Hapus tema bawaan yang tidak terpakai (misalnya *Twenty Twenty-Two*, *Twenty Twenty-Three*) dengan mengeklik detail tema lalu memilih **Delete** di pojok kanan bawah untuk menghemat ruang penyimpanan dan mengurangi risiko keamanan.

#### Metode B: Unggah Berkas `.zip` (Untuk Tema Premium / Kustom)

1. Pada halaman **Appearance > Themes > Add New Theme**, klik tombol **Upload Theme** di bagian atas.
2. Klik **Choose File**, pilih berkas tema berformat `.zip` dari komputer lokal (pastikan bukan file paket dokumentasi gabungan).
3. Klik **Install Now**, lalu klik **Activate** setelah proses ekstraksi berhasil.

---

## 3. Pengaturan Identitas Website dan Konfigurasi Awal

Setelah tema aktif, langkah wajib berikutnya adalah menyelaraskan identitas merek dan struktur teknis dasar agar situs siap dikenali oleh pelanggan maupun mesin pencari Google.

### A. Konfigurasi Identitas Visual (*Site Identity*)

Akses menu **Appearance > Customize > Site Identity** (atau melalui **Settings > General**):

1. **Logo Utama (*Site Logo*):** Unggah logo perusahaan dengan latar belakang transparan (format `.PNG` atau `.WEBP`). Gunakan rasio horizontal yang proporsional (misalnya lebar `200px`–`250px`) agar bilah navigasi (*header*) tetap ramping.
2. **Judul Situs (*Site Title*):** Masukkan nama resmi merek atau perusahaan (contoh: `Nusantara Kopi Roastery`). Judul ini tampil pada bilah judul peramban dan hasil pencarian Google.
3. **Slogan (*Tagline*):** Tuliskan proposisi nilai unik bisnis secara ringkas (maksimal 6–8 kata, contoh: `Biji Kopi Spesialti Nusantara Langsung dari Petani`). Hindari membiarkan teks bawaan *"Just another WordPress site"*.
4. **Ikon Situs (*Site Icon / Favicon*):** Unggah ikon persegi berukuran minimal **`512 × 512` piksel** (format `.PNG`). Ikon ini muncul di tab peramban (*browser tab*), daftar *bookmark*, dan ikon pintasan saat pengguna menyimpan situs ke layar utama ponsel.

### B. Konfigurasi Teknis Esensial (*Best Practice* Pra-Produksi)

1. **Pengaturan Umum (`Settings > General`):**
* Pastikan **Site Language** sesuai dengan target pasar utama (misalnya *Bahasa Indonesia* untuk pasar lokal).
* Atur **Timezone** sesuai lokasi operasional bisnis (misalnya `UTC+8` atau `Makassar` untuk wilayah WITA / Bali) agar penjadwalan publikasi konten promosi akurat.


2. **Struktur Tautan Permanen (`Settings > Permalinks`):**
* Ubah pengaturan bawaan dari *Plain* (`?p=123`) menjadi **Post name** (`[domain.com/nama-halaman/](https://domain.com/nama-halaman/)`).
* Tautan yang bersih dan deskriptif meningkatkan kepercayaan pengguna saat tautan dibagikan di media sosial serta memudahkan algoritma mesin pencari memahami topik halaman.



---

## 4. Studi Kasus & Latihan Mandiri Pertemuan 10

1. **Simulasi Tata Kelola Tim:** Sebuah perusahaan ritel fesyen memiliki 4 orang staf pengelola web: 1 orang konsultan IT eksternal, 1 orang manajer pemasaran digital, dan 2 orang mahasiswa magang penulis artikel blog. Tentukan pembagian *User Role* yang paling tepat untuk masing-masing personel beserta alasan mitigasi risikonya.
2. **Praktik Mandiri:**
* Pasang dan aktifkan tema **Astra** (atau **Kadence**) pada instalasi WordPress lokal Anda.
* Buat akun pengguna baru dengan peran **Editor** dan **Author**.
* Konfigurasikan *Site Title*, *Tagline* bisnis fiktif Anda, unggah *Logo* serta *Site Icon* berukuran `512 × 512 px`, dan ubah *Permalinks* menjadi **Post name**.
* Dokumentasikan tampilan halaman depan (*front-end*) dan pengaturan *Permalinks* sebagai bukti praktikum.
