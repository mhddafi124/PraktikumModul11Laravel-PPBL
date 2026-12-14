# Blog Post API - Modul 11, Bagian E

Memerlukan PHP 8.2+, Composer, dan MySQL atau MariaDB. Jalankan dari folder proyek.

1. Buat database `blog_laravel` dengan collation `utf8mb4_unicode_ci`.
2. Jalankan `composer install`, salin `.env.example` menjadi `.env`, lalu sesuaikan kredensial database.
3. Jalankan `php artisan key:generate`, `php artisan migrate`, dan `php artisan serve --port=8011`.
4. Impor `postman/Modul11_E.postman_collection.json` di Postman. Pilih folder proyek sebagai working directory agar file pengujian terbaca.
5. Jalankan koleksi sesuai urutannya. Atur variabel `baseUrl` jika port berbeda.

Untuk request multipart saat mengubah lampiran, gunakan POST dengan field `_method=PATCH`. Endpoint publik GET `/api/posts/{id}/file` membuka lampiran. Atur batas unggah PHP di atas 5 MB untuk menguji penolakan ukuran dari Form Request.
