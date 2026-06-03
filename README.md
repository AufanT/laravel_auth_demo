# Auth Demo

Sistem autentikasi Laravel dengan **Laravel Breeze** (Blade), fitur registrasi, login, lupa password, edit profil, role admin.

## Fitur Sistem

| Fitur | Keterangan |
|-------|-----------|
| **Registrasi** | Daftar akun baru (name, email, no. HP, password) |
| **Login / Logout** | Login dengan email & password, rate limit 5x percobaan |
| **Lupa Password** | Kirim link reset password via email |
| **Verifikasi Email** | Verifikasi alamat email setelah registrasi |
| **Ganti Password** | Ubah password dari halaman profil |
| **Edit Profil** | Ubah nama, email, no. HP |
| **Hapus Akun** | Hapus akun dengan konfirmasi password |
| **Role Admin** | Halaman admin khusus user dengan role `admin` |
| **Konfirmasi Password** | Verifikasi password sebelum aksi sensitif |

## Persyaratan

- PHP 8.2+
- Composer
- MySQL / MariaDB (XAMPP, Laragon, dll)
- Node.js & NPM (untuk build frontend)

## Instalasi

### 1. Clone Repository

```bash
git clone https://github.com/username/auth-demo.git
cd auth-demo
```

### 2. Install Dependencies

```bash
composer install
npm install
```

### 3. Konfigurasi Environment

```bash
cp .env.example .env
```

Edit file `.env` dan sesuaikan konfigurasi database:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=auth_demo
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Generate App Key

```bash
php artisan key:generate
```

### 5. Buat Database

Buat database `auth_demo` melalui phpMyAdmin atau command:

```sql
CREATE DATABASE auth_demo;
```

### 6. Jalankan Migration

```bash
php artisan migrate
```

### 7. Build Frontend

```bash
npm run build
```

### 8. Jalankan Server

```bash
php artisan serve
```

Buka browser: **http://localhost:8000**

---

## Daftar Route

### Halaman Umum (Guest)

| Method | URL | Nama Route | Fungsi |
|--------|-----|-----------|--------|
| GET | `/` | - | Halaman welcome |
| GET | `/register` | `register` | Form registrasi |
| POST | `/register` | - | Proses registrasi |
| GET | `/login` | `login` | Form login |
| POST | `/login` | - | Proses login |
| GET | `/forgot-password` | `password.request` | Form lupa password |
| POST | `/forgot-password` | `password.email` | Kirim link reset password |
| GET | `/reset-password/{token}` | `password.reset` | Form reset password |
| POST | `/reset-password` | `password.store` | Proses reset password |

### Halaman Khusus Login (Auth)

| Method | URL | Nama Route | Fungsi |
|--------|-----|-----------|--------|
| GET | `/dashboard` | `dashboard` | Halaman dashboard |
| GET | `/profile` | `profile.edit` | Edit profil |
| PATCH | `/profile` | `profile.update` | Simpan perubahan profil |
| DELETE | `/profile` | `profile.destroy` | Hapus akun |
| POST | `/logout` | `logout` | Logout |
| GET | `/verify-email` | `verification.notice` | Notifikasi verifikasi email |
| GET | `/verify-email/{id}/{hash}` | `verification.verify` | Verifikasi email |
| POST | `/email/verification-notification` | `verification.send` | Kirim ulang verifikasi |
| GET | `/confirm-password` | `password.confirm` | Konfirmasi password |
| POST | `/confirm-password` | - | Proses konfirmasi password |
| PUT | `/password` | `password.update` | Ganti password |

### Halaman Admin (Role: admin)

| Method | URL | Nama Route | Fungsi |
|--------|-----|-----------|--------|
| GET | `/admin` | `admin.index` | Daftar semua user |

---

## Role Admin

Secara default semua user terdaftar dengan role `user`. Untuk menjadi admin:

### Promote user ke admin via Tinker

```bash
php artisan tinker
>>> User::where('email', 'email@user.com')->update(['role' => 'admin']);
```

Atau satu baris:

```bash
php artisan tinker --execute="User::where('email', 'email@user.com')->update(['role' => 'admin'])"
```

Setelah itu login dan akses **http://localhost:8000/admin**.

User dengan role `user` yang mencoba akses `/admin` akan mendapat **403 Forbidden**.

---

## Konfigurasi Email (Lupa Password)

### Mode Development (log)

Default `.env`:

```
MAIL_MAILER=log
```

Email reset password akan ditulis ke `storage/logs/laravel.log`. Buka file tersebut, cari link reset, lalu klik.

### Mode Production (Gmail SMTP)

Ubah `.env`:

```
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=emailkamu@gmail.com
MAIL_PASSWORD=app_password_16_karakter
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS=emailkamu@gmail.com
MAIL_FROM_NAME="${APP_NAME}"
```

**Cara buat App Password Gmail:**
1. Aktifkan 2 Factor Authentication di akun Google
2. Masuk ke [App Passwords](https://myaccount.google.com/apppasswords)
3. Pilih "Mail" + device "Other", buat, copy password 16 digit
4. Masukkan sebagai `MAIL_PASSWORD` di `.env`

---

## Struktur Database

### Tabel `users`

| Kolom | Tipe | Keterangan |
|-------|------|-----------|
| id | bigint unsigned | Primary key |
| name | varchar(255) | Nama user |
| email | varchar(255) | Email (unique) |
| no_hp | varchar(15) | No. HP |
| role | enum('user','admin') | Role, default 'user' |
| email_verified_at | timestamp | Nullable |
| password | varchar(255) | Password (hashed) |
| remember_token | varchar(100) | Token remember me |
| created_at | timestamp | |
| updated_at | timestamp | |
