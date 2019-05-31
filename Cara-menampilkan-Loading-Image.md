Pada update pra rilis versi 4.1 untuk image .gif yang muncul saat loading, kini secara default tidak ditampilkan untuk halaman utama dan halaman artikel.

Namun jika ingin menampilkan kembali loading image tersebut, Anda dapat edit script pada file di bawah ini.
1. natra/tempate.php
* hapus tanda <!-- pada baris 11, dan tanda --> pada baris 15

2. natra/layouts/artikel.tpl.php
* hapus tanda <!-- pada baris 12, dan tanda --> pada baris 16