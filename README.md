# Setup Docker untuk Project UAS (Laravel)

Setup ini dipakai untuk menjalankan project **Laravel** tanpa perlu install PHP, Composer, Node.js, database, dan Redis satu per satu di laptop. Semuanya jalan di dalam container Docker.

## Isi Setup

| Service | Container | Fungsi | Port |
|---|---|---|---|
| Nginx | `nginx` | Web server | `80` |
| PHP-FPM 8.4 | `fpm` | Menjalankan PHP / Laravel (+ Xdebug) | `9000` |
| PostgreSQL 14 **atau** MySQL 8.0 | `postgres` / `mysql` | Database (pilih salah satu) | `5432` / `3306` |
| Redis | `redis` | Cache / session / queue | `6379` |
| Composer 2 | `composer` | Tool untuk install package PHP (jalan sekali pakai) | - |
| Node (npm) | `npm` | Tool untuk frontend / Vite (jalan sekali pakai) | - |

Ekstensi PHP yang sudah terpasang: `bcmath`, `pdo_mysql`, `pdo_pgsql`, `pgsql`, `pdo_dblib`, `xdebug`.

## Struktur Folder

```
Setup-Docker/
├── .env                          # Konfigurasi Docker (pilih DB, user, password)
├── docker-compose.yml            # Service utama (nginx, php, redis, composer, npm)
├── docker-compose.mysql.yml      # Service database MySQL
├── docker-compose.postgres.yml   # Service database PostgreSQL
├── nginx/
│   └── default.conf              # Konfigurasi Nginx
├── php-fpm/
│   ├── Dockerfile                # Image PHP + ekstensi
│   ├── php.ini
│   └── www.conf
├── www/
│   └── app/                      # <-- PROJECT LARAVEL TARUH DI SINI
├── db-data/                      # (otomatis dibuat) data database
└── redis-data/                   # (otomatis dibuat) data redis
```

> **Penting:** Nginx membaca project dari `www/app/public`. Jadi isi project Laravel (folder `app`, `public`, `routes`, `artisan`, dll.) harus berada langsung di dalam `www/app/`, **bukan** `www/` dan bukan `www/app/nama-project/`.

---

## 1. Prasyarat

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows / Mac) atau Docker Engine + Docker Compose v2 (Linux)
- Docker sudah dalam keadaan **running**
- Cek dengan:
  ```bash
  docker --version
  docker compose version
  ```
- Pastikan port **80, 5432 (atau 3306), 6379, 9000** tidak sedang dipakai aplikasi lain (XAMPP, Laragon, PostgreSQL lokal, dll.). Matikan dulu kalau ada.

---

## 2. Memilih Database

Buka file `.env` di folder root setup, lalu ubah baris `DB`:

```env
# Pakai PostgreSQL
DB=postgres

# ATAU pakai MySQL
DB=mysql
```

Konfigurasi bawaan database:

| | PostgreSQL | MySQL |
|---|---|---|
| Nama database | `local_db` | `local_db` |
| Username | `postgres` | `admin` |
| Password | `postgres` | `admin` |
| Password root | - | `root` |

Username dan password boleh kamu ganti di `.env` sebelum menjalankan container pertama kali.

---

## 3. Menyiapkan Project Laravel

Pilih salah satu.

### A. Sudah punya project Laravel (clone dari Git / dari kelompok)

Taruh isinya di `www/app/`:

```bash
git clone <url-repo-project> www/app
```

Atau salin manual semua file project ke dalam `www/app/`.

### B. Mulai project baru dari nol

Setelah container dijalankan (langkah 4), jalankan:

```bash
docker compose run --rm -w /var/www/html composer create-project laravel/laravel app
```

> **Catatan:** Opsi `-w` menentukan folder kerja di dalam container. `/var/www/html` adalah isi folder `www/` di laptop kamu, dan `/var/www/html/app` adalah folder `www/app/`. Kalau di laptop kamu masih memakai Docker versi lama, perintahnya bisa ditulis `docker-compose` (pakai tanda hubung) dengan hasil yang sama.

---

## 4. Menjalankan Container

Dari folder root setup (yang ada `docker-compose.yml`):

```bash
docker compose up -d --build
```

- `--build` diperlukan saat **pertama kali** (atau setelah Dockerfile berubah). Proses pertama bisa memakan waktu beberapa menit karena download image dan compile Xdebug.
- Cek semua container sudah jalan:
  ```bash
  docker compose ps
  ```
  Harus ada: `nginx`, `fpm`, `redis`, dan `postgres` **atau** `mysql`.

---

## 5. Setup Project Laravel

Semua perintah dijalankan dari **folder root setup**, bukan dari dalam `www/app`.

### 5.1 Install dependency PHP (Composer)

```bash
docker compose run --rm -w /var/www/html/app composer install
```

### 5.2 Siapkan file `.env` Laravel

File ini **berbeda** dengan `.env` Docker. Lokasinya di `www/app/.env`.

```bash
cp www/app/.env.example www/app/.env
```

(Windows PowerShell: `copy www\app\.env.example www\app\.env`)

Lalu edit `www/app/.env` sesuai database yang kamu pilih.

**Jika pakai PostgreSQL:**

```env
DB_CONNECTION=pgsql
DB_HOST=postgres
DB_PORT=5432
DB_DATABASE=local_db
DB_USERNAME=postgres
DB_PASSWORD=postgres
```

**Jika pakai MySQL:**

```env
DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=local_db
DB_USERNAME=admin
DB_PASSWORD=admin
```

> ⚠️ `DB_HOST` diisi **nama container** (`postgres` atau `mysql`), **bukan** `localhost` atau `127.0.0.1`. Laravel jalan di dalam container, jadi "localhost" artinya container PHP itu sendiri, bukan database.

**Jika project memakai Redis:**

```env
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_CLIENT=predis
```

Ekstensi `phpredis` **tidak** terpasang di image ini, jadi pakai `predis`. Install package-nya kalau belum ada:

```bash
docker compose run --rm -w /var/www/html/app composer require predis/predis
```

### 5.3 Generate app key

```bash
docker compose exec php_fpm php app/artisan key:generate
```

### 5.4 Jalankan migrasi database

```bash
docker compose exec php_fpm php app/artisan migrate
```

Tambahkan `--seed` kalau project punya seeder:

```bash
docker compose exec php_fpm php app/artisan migrate --seed
```

### 5.5 Atur izin folder `storage` dan `bootstrap/cache`

Laravel perlu menulis log, cache, dan session ke dua folder ini. Jalankan tiga perintah berikut supaya izinnya benar dan cache lama dibersihkan:

```bash
docker compose exec -u root php_fpm chown -R www-data:www-data /var/www/html/app/storage /var/www/html/app/bootstrap/cache
docker compose exec -u root php_fpm chmod -R 775 /var/www/html/app/storage /var/www/html/app/bootstrap/cache
docker compose exec php_fpm php /var/www/html/app/artisan optimize:clear
```

- `chown` menjadikan user `www-data` (user yang menjalankan PHP-FPM) pemilik kedua folder.
- `chmod -R 775` memberi izin tulis ke pemilik dan grup.
- `optimize:clear` membersihkan cache konfigurasi, route, dan view.

Langkah ini paling sering dibutuhkan di Linux dan WSL. Kalau nanti muncul error *permission denied* ke `storage/logs/laravel.log`, jalankan lagi tiga perintah ini.

### 5.6 Install dan build frontend (jika project pakai Vite / npm)

```bash
docker compose run --rm -w /var/www/html/app npm install
docker compose run --rm -w /var/www/html/app npm run build
```

### 5.7 Buka di browser

👉 **http://localhost**

---

## 6. Perintah Sehari-hari

| Keperluan | Perintah |
|---|---|
| Menjalankan semua container | `docker compose up -d` |
| Menghentikan semua container | `docker compose down` |
| Melihat status container | `docker compose ps` |
| Melihat log (semua) | `docker compose logs -f` |
| Melihat log service tertentu | `docker compose logs -f php_fpm` |
| Menjalankan perintah artisan | `docker compose exec php_fpm php app/artisan <perintah>` |
| Masuk ke shell container PHP | `docker compose exec php_fpm sh` |
| Composer install / require | `docker compose run --rm -w /var/www/html/app composer <perintah>` |
| npm | `docker compose run --rm -w /var/www/html/app npm <perintah>` |
| Build ulang image PHP | `docker compose build php_fpm` |

Contoh artisan yang sering dipakai:

```bash
docker compose exec php_fpm php app/artisan make:model Produk -m
docker compose exec php_fpm php app/artisan migrate:fresh --seed
docker compose exec php_fpm php app/artisan optimize:clear
```

---

## 7. Mengakses Database dari Luar (DBeaver / TablePlus / pgAdmin)

Dari aplikasi di laptop kamu (bukan dari Laravel), pakai `localhost`:

| | PostgreSQL | MySQL |
|---|---|---|
| Host | `localhost` | `localhost` |
| Port | `5432` | `3306` |
| Database | `local_db` | `local_db` |
| User / Password | sesuai `.env` Docker | sesuai `.env` Docker |

---

## 8. Ganti Database (Postgres ↔ MySQL)

1. Matikan container: `docker compose down`
2. Ubah `DB=` di `.env` Docker
3. Ubah `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD` di `www/app/.env` Laravel
4. Jalankan lagi: `docker compose up -d`
5. Jalankan ulang `php app/artisan migrate`

Data masing-masing database disimpan terpisah di `db-data/postgres` dan `db-data/mysql`.

## 9. Reset Database

```bash
docker compose down
```

Lalu hapus folder `db-data/postgres` (atau `db-data/mysql`), dan jalankan `docker compose up -d` lagi. **Semua data akan hilang.**

---

## 10. Troubleshooting

**`docker compose` error: file `docker-compose.yml;docker-compose.postgres.yml` tidak ditemukan (biasanya di Mac / Linux)**
Pemisah file di `COMPOSE_FILE` berbeda tiap OS. Tambahkan satu baris ini di `.env` Docker, tepat di atas baris `COMPOSE_FILE`:
```env
COMPOSE_PATH_SEPARATOR=;
```

**Port already in use / port is already allocated**
Ada aplikasi lain yang memakai port tersebut (XAMPP/Laragon di port 80, PostgreSQL/MySQL lokal di 5432/3306). Matikan aplikasi tersebut, lalu `docker compose up -d` lagi.

**Halaman `502 Bad Gateway`**
Container PHP belum siap atau crash. Cek dengan `docker compose ps` dan `docker compose logs php_fpm`, lalu coba `docker compose restart`.

**Halaman `404` / `File not found`**
Lokasi project salah. Pastikan file `artisan` ada di `www/app/artisan`, dan folder `public` ada di `www/app/public`.

**`SQLSTATE[HY000] [2002] Connection refused` / `could not translate host name`**
`DB_HOST` di `www/app/.env` masih `127.0.0.1` / `localhost`. Ganti menjadi `postgres` atau `mysql`. Pastikan juga container database berjalan (`docker compose ps`).

**`Class "Predis\Client" not found` / `Class "Redis" not found`**
Project memakai Redis tapi belum pakai predis. Ikuti langkah Redis di bagian 5.2.

**`The stream or file "storage/logs/laravel.log" could not be opened` / permission denied (Linux / WSL)**
Atur ulang pemilik dan izin folder storage dan cache (sama dengan langkah 5.5):
```bash
docker compose exec -u root php_fpm chown -R www-data:www-data /var/www/html/app/storage /var/www/html/app/bootstrap/cache
docker compose exec -u root php_fpm chmod -R 775 /var/www/html/app/storage /var/www/html/app/bootstrap/cache
docker compose exec php_fpm php /var/www/html/app/artisan optimize:clear
```

**`Vite manifest not found`**
Frontend belum di-build. Jalankan langkah 5.6.

**Perubahan di `Dockerfile` / `php.ini` tidak berpengaruh**
Build ulang image: `docker compose up -d --build`.

**Halaman terasa lambat**
Xdebug aktif terus di setup ini. Itu normal untuk debugging, tapi kalau terasa berat, tanyakan ke dosen / asisten cara menonaktifkannya.

---

## Catatan

- Jangan commit isi folder `db-data/` dan `redis-data/` ke Git.
- Jangan menjalankan `docker compose down -v` kalau tidak ingin kehilangan data volume.
- Kalau mentok, sertakan output dari `docker compose ps` dan `docker compose logs` saat bertanya.
