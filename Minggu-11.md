# Pertemuan 11: Pendalaman Dasbor, Child Theme, Starter Templates, dan Navigasi Website

## 1. Penguatan Kendali Dasbor & Keamanan Kustomisasi Tema (*Child Theme*)

Pada pertemuan sebelumnya, telah mengenal menu utama dasbor dan pemasangan tema dasar. Dalam praktik bisnis digital yang berkelanjutan, melakukan modifikasi langsung pada berkas tema induk (*Parent Theme*) berisiko tinggi: ketika tema induk mendapat pembaruan keamanan atau fitur, seluruh perubahan kode kustom akan tertimpa dan hilang.

### Konsep *Parent Theme* vs. *Child Theme*

* **Parent Theme:** Tema utama yang menyediakan seluruh struktur tata letak, fungsi inti, dan pembaruan berkala dari pengembang tema.
* **Child Theme:** Tema turunan yang mewarisi fitur serta tampilan *Parent Theme*, tetapi menyimpan modifikasi khusus bisnis (cuplikan kode PHP di `functions.php`, aturan gaya di `style.css`, atau *template* halaman khusus) di folder terpisah.

### Praktikum: Membuat dan Mengaktifkan *Child Theme* Secara Manual

1. Buka direktori tema di server lokal (`wp-content/themes/`) dan buat folder baru bernama `astra-child` (atau sesuai nama tema induk).
2. Buat berkas `style.css` di dalam folder tersebut dengan *header* komentar wajib:
```css
/*
Theme Name: Astra Child Bisnis Digital
Template: astra
Version: 1.0.0
*/

```


*(Nilai `Template` harus sama persis dengan nama folder tema induk, misalnya `astra`.)*
3. Buat berkas `functions.php` untuk memuat *stylesheet* tema induk secara benar:
```php
<?php
add_action( 'wp_enqueue_scripts', function () {
    wp_enqueue_style( 'parent-style', get_template_directory_uri() . '/style.css' );
} );

```


4. Masuk ke **Appearance > Themes** pada dasbor `wp-admin`, lalu klik **Activate** pada tema **Astra Child Bisnis Digital**.
5. Pantau kondisi situs melalui **Tools > Site Health** di menu navigasi kiri dasbor untuk memastikan tidak ada peringatan *error* PHP atau konflik skrip setelah aktivasi.

---

## 2. Percepatan Pengembangan dengan *Starter Templates*

Dalam bisnis digital, waktu peluncuran (*time-to-market*) sangat menentukan daya saing validasi produk atau kampanye. Menggunakan *Starter Templates* (pustaka templat siap pakai berbasis tema seperti Astra/Kadence) membantu tim menyusun kerangka halaman secara cepat sebelum mengisi konten merek yang sesungguhnya.

### Strategi Memilih *Starter Templates* untuk Kebutuhan Bisnis

* **Sesuaikan Arsitektur Konten, Bukan Sekadar Warna:** Pilih templat yang struktur bagiannya (*hero section*, blok keunggulan, daftar layanan/produk, testimoni, dan *call-to-action*) mendekati model bisnis Anda. Warna dan font dapat disesuaikan kemudian.
* **Utamakan Versi Gratis yang Bersih (*Free / Non-Premium*):** Untuk pembelajaran dan proyek awal, gunakan templat gratis agar tidak bergantung pada lisensi berbayar tambahan.
* **Evaluasi Beban Halaman:** Setelah mengimpor templat, periksa jumlah halaman dan *widget* yang dibuat otomatis agar situs tetap rapi dan mudah dikelola.

### Praktikum: Impor *Starter Templates*

1. Pada dasbor `wp-admin`, buka **Plugins > Add New Plugin**, cari **Starter Templates**, lalu klik **Install Now** dan **Activate**.
2. Akses **Appearance > Starter Templates**, lalu pilih *page builder* yang digunakan pada kelas ini (misalnya **Elementor** atau **Block Editor**).
3. Filter templat berdasarkan kategori bisnis (seperti *Business*, *Local Business*, atau *E-Commerce*), pilih opsi gratis, lalu klik **Preview**.
4. Pada panel pengaturan impor, unggah logo awal jika diperlukan, atur palet warna dan kombinasi huruf (*font*), lalu klik **Submit & Build My Website** untuk mengimpor halaman contoh dan aset visual bawaan.

---

## 3. Penyelarasan Identitas Website & Arsitektur Menu Navigasi

Identitas situs yang konsisten membangun kredibilitas merek, sedangkan menu navigasi yang terstruktur mengarahkan pengunjung menuju tindakan bisnis utama (mengenal produk, membaca panduan/artikel, atau menghubungi tim penjualan).

### A. Audit Identitas Website Lanjutan

Setelah mengimpor *Starter Templates*, lakukan pemeriksaan ulang pada identitas situs agar tidak tertinggal identitas bawaan templat:

* **Site Title & Tagline (`Settings > General`):** Pastikan nama merek dan ringkasan nilai bisnis sudah menggunakan bahasa serta istilah target pasar Anda.
* **Logo & Site Icon (`Appearance > Customize > Site Identity`):** Pastikan logo terlihat tajam pada latar *header* dan ikon situs (`512 × 512 px`) sudah terpasang sehingga mudah dikenali di tab peramban.

### B. Merancang dan Mengatur Menu Navigasi (`Appearance > Menus`)
