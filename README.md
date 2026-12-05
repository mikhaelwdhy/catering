# CateringKu - Sistem Pemesanan Paket Catering

Aplikasi web menggunakan **Laravel**, **Laravel Breeze**, **Blade**, **Tailwind CSS**, dan **MySQL** untuk mengelola kategori paket catering, kuota produksi harian, batas minimal pesanan (MOQ), aturan pemesanan minimal H-2, serta verifikasi pesanan berbasis role (`admin` dan `user`).

## Skema Relasi Tabel

| Tabel      | Kolom Penting                                                                                                                                                                                             |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User       | `id`, `name`, `email`, `password`, `role`, `phone`                                                                                                                                                        |
| Categories | `id`, `name`, `description`, `price`, `min_order`, `daily_quota`                                                                                                                                          |
| Packages   | `id`, `category_id`, `name`, `description`, `price`, `min_order`, `daily_quota`, `image`                                                                                                                  |
| Orders     | `id`, `order_code`, `user_id`, `package_id`, `event_name`, `event_date`, `event_address`, `portions`, `price_per_portion`, `total_price`, `penalty_fee`, `payment_proof`, `status`, `notes`, `admin_note` |

Relasi Eloquent:

Category hasMany Package, Package belongsTo Category

Package hasMany Order, Order belongsTo Package

User hasMany Order, Order belongsTo User

## Langkah Instalasi

Jalankan perintah berikut di terminal, pastikan sudah berlokasi di folder project:

    ```bash
    git clone <URL_REPOSITORY_GITHUB_NAMA FOLDER>
    cd catering-app

    composer install && composer update
    npm install && npm run build

    buka file .env dan sesuaikan pengaturan database
    copy .env.example .env

    php artisan migrate --seed
    php artisan storage:link
    php artisan serve
    ```

## Akun Demo

    admin@catering.test / password
    budi@catering.test / password
    agus@catering.test / password
