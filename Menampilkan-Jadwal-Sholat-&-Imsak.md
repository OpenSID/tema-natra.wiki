Saat ini Tema Natra dapat menampilkan Jadwal Sholat dan Imsak berdasarkan Kota yang ingin ditampilkan.

Silakan update Tema Natra per 13/04/2020 15:48 WIB

## 1. Tambah Widget Baru

Buat Widget Baru dan pilih Jenis Widget Statis, lalu ketik `jadwal_sholat.php` pada kolom nama file widget (.php)

> Cara membuat widget :
> Login Halaman Siteman, lalu masuk ke menu Admin Web -> Widget.

## 2. Setting Nama Kabupaten/Kota

Untuk dapat menampilkan sesuai kab/kota masing-masing,
sisipkan baris berikut ke dalam file desa/config/config.php

`$config['kode_kota'] = 845;  // kode 845 untuk Kabupaten Kotawaringin Barat.`

Daftar kode kab/kota lainnya dapat lihat di:
[Klik Disini](https://natairaya.desa.id/kode.php)

