Tema Natra versi 4.1 telah menyesuaikan dengan diterapkannya Teks Berjalan pada OpenSID yang dikelola terpisah dari artikel.

Namun bagi para pengguna OpenSID yang masih ingin menggunakan OpenSID versi lawas (versi 19.05 ke bawah), dapat melakukan beberapa langkah sebagai berikut agar teks berjalan dapat berfungsi.

* Edit file bottom_content_left.php dan ubah baris 16 sampai baris 26
* Edit file artikel.php dan ubah baris 5 sampai baris 15

Ubah baris pada masing-masing file di atas menjadi:

<marquee style="font-family: Oswald" onmouseover="this.stop()" onmouseout="this.start()"><?= $teks_berjalan?></marquee>

Demikian, semoga mambantu.

Terima kasih.