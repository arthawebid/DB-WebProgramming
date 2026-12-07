# PERTEMUAN 9 & 10: Ekosistem WordPress & Theme

**Mata Kuliah:** Web Programming  
**Waktu:** 100 Menit  

## A. TUJUAN PEMBELAJARAN (SUB-CPMK)
Mahasiswa mampu menjelaskan konsep ekosistem tema pada WordPress dan melakukan instalasi tema beserta integrasi plugin *Starter Templates* untuk merancang purwarupa website bisnis secara cepat.

## B. DASAR TEORI
1. **CMS WordPress:** Memisahkan antara konten (database) dan desain visual (Theme), memungkinkan perubahan desain tanpa kehilangan data.
2. **Tema (Theme) & Plugin:** Tema adalah struktur desain grafis, sedangkan Plugin adalah perangkat lunak tambahan yang mengekspansi fungsionalitas fitur tanpa perlu menulis kode (misal: plugin *Starter Templates*).

## 1. Pengenalan Ekosistem WordPress dalam Bisnis Digital

Dalam ekosistem digital modern, perusahaan membutuhkan infrastruktur web yang tangkas (*agile*), hemat biaya operasional, dan mudah dikelola oleh tim non-teknis (seperti tim pemasaran dan konten) maupun dikembangkan lebih lanjut oleh tim pengembang.

* **Dominasi Pasar dan Skalabilitas:** WordPress menggerakkan lebih dari 43% situs web di seluruh dunia, mulai dari blog UMKM, profil perusahaan (*company profile*), portal berita, hingga toko daring berskala besar (*e-commerce*).
* **Perbedaan Krusial (`WordPress.org` vs `WordPress.com`):**

| Aspek Perbandingan | WordPress.org (Self-Hosted) | WordPress.com (Hosted SaaS) |
| --- | --- | --- |
| **Kepemilikan Data & Kode** | Penuh (100% milik bisnis) | Terbatas pada ketentuan penyedia layanan |
| **Kustomisasi Tema & Plugin** | Bebas memasang tema/plugin kustom maupun pihak ketiga | Terbatas (fitur penuh hanya pada paket berbayar mahal) |
| **Monetisasi & Iklan** | Bebas memasang iklan atau gerbang pembayaran (*payment gateway*) apa pun | Dibatasi pada paket gratis/dasar |
| **Infrastruktur Server** | Dikelola sendiri (Hosting/VPS) | Dikelola otomatis oleh Automattic |
| **Relevansi Bisnis Digital** | **Standar industri** untuk membangun aset digital jangka panjang | Cocok hanya untuk prototipe cepat atau blog personal |

* **Empat Pilar Ekosistem WordPress:**
1. **Core (Inti Sistem):** Kode sumber terbuka (*open-source*) berbasis PHP yang menangani autentikasi, manajemen konten, dan perutean URL.
2. **Themes (Tema):** Lapisan presentasi (*front-end*) yang mengatur tata letak, tipografi, dan identitas visual merek.
3. **Plugins (Pengaya):** Modul fungsional untuk menambah fitur bisnis spesifik tanpa mengubah kode inti (contoh: WooCommerce untuk toko daring, Yoast SEO untuk optimasi mesin pencari).
4. **REST API:** Antarmuka yang memungkinkan WordPress terhubung dengan aplikasi pihak ketiga, aplikasi seluler, maupun sistem ERP/CRM perusahaan.



---

## 2. Arsitektur Teknis WordPress

WordPress bekerja menggunakan arsitektur **LAMP/LEMP Stack** (*Linux, Apache/Nginx, MySQL/MariaDB, PHP*). Memahami arsitektur ini membantu praktisi bisnis digital dalam mengambil keputusan terkait pemilihan server, keamanan data pelanggan, dan kecepatan akses situs (*page speed*).

### A. Alur Pemrosesan Permintaan (*Request Lifecycle*)

1. **Permintaan Pengguna (*Client Request*):** Pengunjung mengakses URL situs melalui peramban (*browser*).
2. **Web Server (Apache / Nginx):** Menerima permintaan HTTP/HTTPS dan meneruskannya ke mesin pemroses PHP (seperti PHP-FPM).
3. **Eksekusi Kode Inti & Hook:** WordPress memuat berkas `wp-config.php`, menghubungkan ke basis data, lalu mengeksekusi inti sistem, plugin aktif, dan tema.
4. **Kueri Basis Data (MySQL / MariaDB):** PHP mengambil data dinamis (teks artikel, harga produk, data pengguna) dari tabel-tabel MySQL.
5. **Render HTML:** Server menyusun hasil kueri ke dalam struktur HTML/CSS/JavaScript dan mengirimkannya kembali ke peramban pengunjung.

### B. Struktur Direktori Inti WordPress

Saat mengunduh paket WordPress, terdapat tiga folder utama dan berkas konfigurasi di direktori akar (*root directory*):

* `wp-admin/`: Berisi seluruh kode antarmuka dasbor administrator. **Dilarang memodifikasi berkas di dalam folder ini.**
* `wp-includes/`: Berisi pustaka fungsi inti PHP, kelas (*classes*), dan skrip bawaan WordPress.
* `wp-content/`: **Area kerja utama pengembang dan bisnis.** Menyimpan folder `themes/`, `plugins/`, dan `uploads/` (aset media gambar/dokumen).
* `wp-config.php`: Berkas krusial yang menyimpan kredensial koneksi basis data (`DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`) serta kunci keamanan enkripsi (*Authentication Unique Keys and Salts*).

### C. Struktur Tabel Basis Data Utama

Secara bawaan, instalasi standar WordPress membuat **12 tabel inti** (dengan awalan baku `wp_`):

* `wp_posts`: Menyimpan seluruh konten (halaman, artikel blog, menu navigasi, hingga data produk WooCommerce).
* `wp_postmeta`: Menyimpan metadata tambahan dari setiap entri di `wp_posts` (misalnya harga produk, stok, atau tata letak halaman).
* `wp_users` & `wp_usermeta`: Menyimpan data akun pengguna, pelanggan, administrator, serta hak akses (*roles*).
* `wp_options`: Menyimpan pengaturan global situs (URL situs, nama merek, tema aktif, dan daftar plugin aktif).
* `wp_terms`, `wp_term_taxonomy`, `wp_term_relationships`: Mengelola sistem pengelompokan konten seperti kategori (*Categories*) dan label (*Tags*).

---

## 3. Panduan Praktikum: Instalasi WordPress Lokal

Sebelum meluncurkan situs ke server produksi (*live hosting*), tim pengembang wajib melakukan pengembangan di lingkungan lokal (*localhost*) untuk menghindari biaya server selama masa pembuatan dan mencegah gangguan akses bagi pengguna publik.

### Tahap 1: Persiapan Lingkungan Server Lokal

1. Instal aplikasi bundel server lokal seperti **XAMPP** atau **Laragon** di komputer.
2. Buka panel kontrol aplikasi tersebut, lalu jalankan modul **Apache** (Web Server) dan **MySQL** (Database Server) hingga indikator status menyala hijau.

### Tahap 2: Pembuatan Basis Data (*Database*)

1. Buka peramban dan akses `http://localhost/phpmyadmin`.
2. Klik menu **Databases** (Basis Data) pada bilah navigasi atas.
3. Masukkan nama basis data pada kolom *Database name*, misalnya `db_bisnisdigital` (gunakan huruf kecil tanpa spasi).
4. Pilih *Collation* `utf8mb4_unicode_ci` untuk mendukung karakter internasional dan emoji, lalu klik **Create**.

### Tahap 3: Penempatan Berkas WordPress

1. Unduh paket instalasi terbaru dari situs resmi `wordpress.org/download`.
2. Ekstrak berkas `.zip` hasil unduhan sehingga menghasilkan folder bernama `wordpress`.
3. Pindahkan folder tersebut ke dalam direktori publik server lokal:
* **XAMPP:** `C:\xampp\htdocs\`
* **Laragon:** `C:\laragon\www\`


4. Ubah nama folder `wordpress` menjadi nama proyek bisnis Anda, misalnya `toko-digital`.

### Tahap 4: Konfigurasi Instalasi Web (*5-Minute Install*)

1. Buka peramban dan akses alamat `http://localhost/toko-digital`.
2. Pilih bahasa antarmuka (Bahasa Indonesia atau English), lalu klik **Continue**.
3. Pada layar informasi persiapan basis data, klik **Let's go!**.
4. Isi formulir koneksi basis data dengan parameter berikut:
* **Database Name:** `db_bisnisdigital`
* **Username:** `root` (bawaan server lokal)
* **Password:** *(kosongkan untuk XAMPP/Laragon bawaan)*
* **Database Host:** `localhost`
* **Table Prefix:** `wp_` (pada server produksi disarankan menggantinya menjadi kombinasi acak seperti `wp_bd26_` untuk mencegah serangan *SQL Injection*)


5. Klik **Submit**, kemudian klik **Run the installation**.
6. Lengkapi informasi identitas awal situs dan akun administrator:
* **Site Title:** Nama perusahaan/proyek bisnis.
* **Username & Password:** Kredensial login administrator (catat dengan aman).
* **Your Email:** Alamat surel aktif administrator.
* **Search Engine Visibility:** Biarkan tidak tercentang agar situs dapat diindeks mesin pencari saat sudah daring.


7. Klik **Install WordPress**, lalu uji coba masuk ke halaman dasbor melalui `http://localhost/toko-digital/wp-admin`.

---

## 4. Studi Kasus & Latihan Mandiri Pertemuan 9

1. **Analisis Keputusan Infrastruktur:** Sebuah rintisan (*startup*) kuliner lokal ingin membuat situs pemesanan katering daring dengan integrasi pembayaran otomatis (QRIS/Virtual Account) dan pelacakan kurir. Jelaskan mengapa tim teknologi harus memilih **WordPress.org** dibandingkan **WordPress.com** paket gratis ditinjau dari aspek arsitektur dan skalabilitas bisnis.
2. **Praktik Mandiri:** Lakukan instalasi WordPress di komputer masing-masing menggunakan nama basis data `db_nim_nama` dan nama folder proyek `bisnis_nim`. Kumpulkan tangkapan layar (*screenshot*) halaman dasbor `wp-admin` dan struktur 12 tabel pada `phpMyAdmin` sebagai bukti penyelesaian praktikum.

## D. LEMBAR KERJA PRAKTIKUM

### 1. Instalasi dan Aktivasi Tema Astra
1. Login ke Dashboard WordPress (`localhost/namaprojek/wp-admin` atau melalui domain Anda).
2. Masuk ke menu **Appearance > Themes**.
3. Klik **Add New Theme**, cari **Astra**.
4. Klik **Install**, lalu **Activate**.

### 2. Instalasi Plugin Starter Templates
1. Masuk ke menu **Plugins > Add New Plugin**.
2. Cari **Starter Templates** (dikembangkan oleh Brainstorm Force).
3. Klik **Install Now**, lalu **Activate**.

### 3. Mengimpor Template Website
1. Buka menu **Appearance > Starter Templates**, pilih **Classic Starter Templates**.
2. Pilih Page Builder **Elementor**.
3. Cari template yang relevan dengan sektor bisnis/industri (contoh: Restaurant/Local Business). Pastikan memilih yang gratis.
4. Pada wizard *Skip & Continue* bagian logo dan warna.
5. Di bagian akhir, centang opsi *Import Customizer Settings, Widgets*, dan *Content*. Klik **Submit & Build My Website**.
6. Tunggu hingga proses 100%, lalu klik **View Your Website** untuk melihat hasil akhirnya.
