<p align="center">
  <b>Politeknik Negeri Batam</b><br>
  Program Studi Teknik Informatika<br>
  <code>PBL IF4PC-09</code>
</p>

<h1 align="center">
  <br>
  🗑️ WasteTrack
  <br>
  <sub>Digital Tracking Waste System Polibatam</sub>
  <br>
</h1>

<p align="center">
  <b>Sistem Digital Tracking &amp; Manajemen Sampah Berbasis IoT</b><br>
  <i>Solusi terintegrasi antara perangkat keras IoT, aplikasi mobile Flutter, dan backend web Laravel untuk pengelolaan sampah yang akurat dan real-time.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" />
  <img src="https://img.shields.io/badge/Flutter-3.x-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
  <img src="https://img.shields.io/badge/ESP32-PlatformIO-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
  <img src="https://img.shields.io/badge/PHP-8.2+-777BB4?style=for-the-badge&logo=php&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Supported-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

---

## 👥 Tim Proyek

<table align="center">
  <thead>
    <tr>
      <th>Peran</th>
      <th>Nama</th>
      <th>NIM</th>
      <th>Kontak</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>🏆 <b>Ketua Tim</b></td>
      <td>Alif Fajriadi</td>
      <td><code>3312401103</code></td>
      <td><a href="mailto:aliffajriadi@gmail.com">aliffajriadi@gmail.com</a></td>
    </tr>
    <tr>
      <td>👤 <b>Anggota</b></td>
      <td>Naylah Amirah Az Zikra</td>
      <td><code>3312401013</code></td>
      <td>—</td>
    </tr>
    <tr>
      <td>🎓 <b>Project Manager</b></td>
      <td>Muchamad Fajri Amirul Nasrullah, S.ST., M.Sc</td>
      <td>—</td>
      <td>—</td>
    </tr>
    <tr>
      <td>🏢 <b>Project Client</b></td>
      <td>Windy Stefani, M.Eng.</td>
      <td>—</td>
      <td>—</td>
    </tr>
  </tbody>
</table>

---

<p align="center">
  <img src="./poster.png" alt="WasteTrack Poster" width="100%" />
</p>

---

## 📋 Daftar Isi


- [Tentang Proyek](#-tentang-proyek)
- [Arsitektur Sistem](#-arsitektur-sistem)
- [Fitur Utama](#-fitur-utama)
- [Struktur Repositori](#-struktur-repositori)
- [Komponen Sistem](#-komponen-sistem)
  - [1. Backend Web (Laravel)](#1--backend-web-laravel)
  - [2. Aplikasi Mobile (Flutter)](#2--aplikasi-mobile-flutter)
  - [3. Perangkat IoT (ESP32)](#3--perangkat-iot-esp32)
- [Alur Kerja Sistem](#-alur-kerja-sistem)
- [API Endpoints](#-api-endpoints)
- [Panduan Instalasi](#-panduan-instalasi)
  - [Prasyarat](#prasyarat)
  - [Setup Backend Web](#setup-backend-web)
  - [Setup Aplikasi Mobile](#setup-aplikasi-mobile)
  - [Setup Perangkat IoT](#setup-perangkat-iot)
- [Konfigurasi](#-konfigurasi)
- [Docker](#-docker)
- [Kontributor](#-kontributor)

---

## 🧐 Tentang Proyek

**WasteTrack** adalah sistem manajemen dan pelacakan sampah digital yang dikembangkan sebagai Proyek Berbasis Learning (PBL). Sistem ini menghubungkan tiga komponen utama — perangkat timbangan berbasis **ESP32 (IoT)**, **aplikasi mobile Flutter**, dan **backend REST API berbasis Laravel** — dalam satu ekosistem terintegrasi.

Sistem ini dirancang untuk membantu **PIC (Person in Charge)** di lapangan mencatat, memantau, dan melaporkan data sampah secara digital, mulai dari sampah masuk, sampah olahan, hingga sampah keluar. Proses penimbangan dilakukan secara otomatis melalui perangkat IoT yang terhubung ke sistem via Wi-Fi.

---

## 🏗️ Arsitektur Sistem

```
┌──────────────────────────────────────────────────────────────┐
│                        WasteTrack System                     │
│                                                              │
│   ┌─────────────┐      REST API      ┌──────────────────┐   │
│   │  IoT Device │ ─────────────────► │  Backend Laravel  │   │
│   │   (ESP32)   │ ◄──────────────── │  (REST API + Web  │   │
│   │             │   JSON Response   │       Admin)      │   │
│   └─────────────┘                   └──────────────────┘   │
│          │                                    ▲              │
│          │ Wi-Fi                              │ REST API     │
│          │ (HTTPS)                            │ (HTTPS)      │
│          ▼                                    │              │
│   ┌─────────────┐                    ┌──────────────────┐   │
│   │ LCD 16x2    │                    │  Mobile App      │   │
│   │ Load Cell   │                    │  (Flutter)       │   │
│   │ LED & Buzzer│                    │  Android / iOS   │   │
│   └─────────────┘                    └──────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

---

## ✨ Fitur Utama

### 🌐 Backend Web (Admin Panel + REST API)
- **Manajemen Pengguna** — Admin dapat mengelola akun PIC (Person in Charge)
- **Dashboard Real-time** — Visualisasi data sampah masuk, olahan, dan keluar
- **Laporan Harian** — Rekap laporan per hari dengan filter dan export
- **Manajemen Master Data** — Kategori sampah, sub-kategori, lokasi sumber, metode keluar
- **Notifikasi B3** — Peringatan otomatis untuk limbah berbahaya (B3)
- **REST API** — Endpoint lengkap untuk kebutuhan mobile app dan IoT
- **Autentikasi Sanctum** — Token-based authentication yang aman

### 📱 Aplikasi Mobile (Flutter)
- **Login & Autentikasi** — Sistem login aman dengan session management
- **Dashboard PIC** — Ringkasan data dan statistik sampah
- **Input Sampah Masuk** — Pencatatan sampah masuk manual dengan foto bukti
- **Input Sampah Olahan** — Pencatatan hasil pengolahan sampah
- **Input Sampah Keluar** — Pencatatan sampah yang dijual/dibuang
- **Riwayat Laporan** — Histori semua transaksi yang dilakukan PIC
- **Laporan Kendala** — Pelaporan masalah lapangan dengan kategori
- **Integrasi IoT** — Pairing dengan timbangan IoT untuk penimbangan otomatis
- **Pengaturan Profil** — Ubah data profil dan password

### ⚙️ Perangkat IoT (ESP32)
- **Penimbangan Otomatis** — Load cell HX711 untuk pengukuran berat akurat
- **Sistem Pairing** — Autentikasi aman antara device dan PIC via kode 4 digit
- **State Machine** — 6 state: Idle, Sleeping, Check Session, Fetch Code, Waiting, Measuring
- **Tampilan LCD** — Informasi real-time ditampilkan di LCD I2C 16x2
- **Indikator LED & Buzzer** — Umpan balik visual dan audio untuk setiap aksi
- **Mode Hemat Energi** — Sleep mode otomatis setelah 15 detik tidak ada aktivitas
- **Auto Wake** — Terjaga otomatis saat berat > 0.3 kg terdeteksi
- **Multi-Kategori** — Navigasi sub-kategori sampah langsung di perangkat
- **Session Persistence** — Sesi tetap aktif sampai PIC logout dari mobile

---

## 📁 Struktur Repositori

Repositori ini menggunakan **Git Submodules** untuk mengelola tiga sub-proyek secara terpisah:

```
WasteTrack/                                   ← Root Repositori (Monorepo)
├── .gitmodules                               ← Konfigurasi submodule
├── README.md                                 ← Dokumentasi ini
│
├── web-digital-tracking-waste-system/        ← Submodule: Backend Laravel
│   ├── app/
│   │   ├── Http/Controllers/
│   │   │   ├── Admin/                        ← Controller panel admin
│   │   │   └── Api/                          ← Controller REST API
│   │   └── Models/                           ← Eloquent Models
│   ├── database/
│   │   └── migrations/                       ← 33 migration files
│   ├── routes/
│   │   ├── api.php                           ← Definisi API routes
│   │   └── web.php                           ← Definisi Web routes
│   ├── docker/                               ← Konfigurasi Docker
│   ├── docker-compose.yml                    ← Docker Compose (dev)
│   ├── docker-compose.prod.yml               ← Docker Compose (prod)
│   └── composer.json
│
├── mobile-digital-tracking-waste-system/     ← Submodule: Flutter App
│   ├── lib/
│   │   ├── core/
│   │   │   ├── constants/                    ← API constants & config
│   │   │   └── theme/                        ← App theme
│   │   ├── features/
│   │   │   ├── auth/                         ← Login, splash, user model
│   │   │   ├── dashboard/                    ← Halaman dashboard
│   │   │   ├── waste_entry/                  ← Input sampah masuk
│   │   │   ├── waste_data/                   ← Lihat data sampah
│   │   │   ├── waste_out/                    ← Input sampah keluar
│   │   │   ├── processed_waste/              ← Input sampah olahan
│   │   │   ├── iot/                          ← Integrasi IoT pairing
│   │   │   ├── history/                      ← Riwayat laporan
│   │   │   ├── report/                       ← Laporan kendala
│   │   │   ├── settings/                     ← Pengaturan profil
│   │   │   └── navigation/                   ← Bottom navigation
│   │   └── main.dart
│   └── pubspec.yaml
│
└── iot-digital-tracking-waste-system/        ← Submodule: ESP32 Firmware
    ├── src/
    │   └── main.cpp                          ← Firmware utama (FreeRTOS)
    ├── include/                              ← Header files
    ├── lib/                                  ← Library lokal
    └── platformio.ini                        ← Konfigurasi PlatformIO
```

---

## 🔧 Komponen Sistem

### 1. 🌐 Backend Web (Laravel)

Backend dibangun menggunakan **Laravel 12** dengan **Laravel Sanctum** untuk autentikasi API.

**Tech Stack:**

| Teknologi | Versi | Kegunaan |
|-----------|-------|----------|
| PHP | ^8.2 | Runtime |
| Laravel | ^12.0 | Framework utama |
| Laravel Sanctum | ^4.0 | API Token Auth |
| Laravel DomPDF | * | Export PDF laporan |
| Maatwebsite Excel | * | Export Excel laporan |
| MySQL | 8.0 | Database production |
| SQLite | latest | Database development |

**Tabel Database Utama:**

| Tabel | Deskripsi |
|-------|-----------|
| `users` + `roles` | Manajemen pengguna (Admin & PIC) |
| `waste_category` + `waste_sub_category` | Hierarki kategori sampah |
| `waste_entry` | Data sampah masuk (manual & IoT) |
| `processed_waste_data` | Data sampah olahan |
| `waste_out_data` | Data sampah keluar |
| `iot_auth_sessions` | Sesi pairing IoT device |
| `report` | Laporan kendala lapangan |
| `source_location_waste` | Lokasi sumber sampah |
| `waste_b3_detail` | Detail limbah B3 |

---

### 2. 📱 Aplikasi Mobile (Flutter)

Aplikasi mobile dibangun dengan **Flutter** menggunakan arsitektur berbasis fitur (feature-based).

**Tech Stack:**

| Package | Versi | Kegunaan |
|---------|-------|----------|
| Flutter SDK | ^3.11.5 | Framework |
| `http` | ^1.6.0 | HTTP requests ke API |
| `shared_preferences` | ^2.5.5 | Penyimpanan sesi lokal |
| `google_fonts` | ^6.2.1 | Tipografi |
| `image_picker` | ^1.2.2 | Upload foto bukti |
| `intl` | ^0.20.0 | Formatting tanggal & angka |
| `flutter_localizations` | SDK | Lokalisasi bahasa |

**Alur IoT Pairing di Mobile App:**

```
1. PIC buka menu "Integrasi IoT"
2. PIC masukkan kode 4-digit yang tampil di ESP32 (contoh: A7B2)
3. Tekan "HUBUNGKAN ALAT"
4. Sistem validasi kode → status berubah ke "paired"
5. ESP32 otomatis masuk ke STATE_MEASURING
6. Setelah selesai, PIC tekan "Logout dari Perangkat"
7. ESP32 kembali generate kode baru untuk sesi berikutnya
```

---

### 3. ⚙️ Perangkat IoT (ESP32)

Firmware ditulis dalam **C++ Arduino** menggunakan **PlatformIO** dan berjalan di atas **FreeRTOS** dengan 4 task paralel.

**Hardware Requirements:**

| Komponen | Pin / Address | Fungsi |
|----------|---------------|--------|
| ESP32 Dev Module | — | Mikrokontroler utama |
| LCD I2C 16x2 | SDA:14, SCL:26, Addr:0x27 | Tampilan informasi |
| Load Cell + HX711 | DOUT:4, SCK:5 | Sensor berat |
| PCF8574 I/O Expander | SDA:13, SCL:25, Addr:0x20 | 2 LED + 2 Tombol |
| Buzzer | PIN:32 | Indikator audio |

**Library PlatformIO:**

```ini
lib_deps =
    bogde/HX711 @ ^0.7.5
    marcoschwartz/LiquidCrystal_I2C @ ^1.1.4
    bblanchon/ArduinoJson @ ^7.1.0
```

**FreeRTOS Tasks:**

| Task | Core | Stack (bytes) | Fungsi |
|------|------|---------------|--------|
| `vTaskLCD` | Core 1 | 4096 | Update tampilan LCD berdasarkan state |
| `vTaskIO` | Core 1 | 2048 | Baca tombol, kontrol LED & buzzer |
| `vTaskLoadCell` | Core 1 | 2048 | Baca berat dari load cell setiap 150ms |
| `vTaskNetwork` | Core 0 | 8192 | Koneksi WiFi, HTTP request, state machine |

**State Machine Diagram:**

```
                   ┌─────────────────┐
              ┌───►│   STATE_IDLE    │◄──────────────────┐
              │    │  (Tampil berat) │                   │
              │    └────────┬────────┘                   │
              │             │ Tombol ditekan             │
              │    ┌────────▼────────┐                   │
              │    │ STATE_CHECK_    │                   │
              │    │    SESSION      │                   │
              │    └────────┬────────┘                   │
              │         ┌───┴───┐                        │
              │    (valid)   (invalid)                   │
              │         │       │                        │
              │    ┌────▼───┐ ┌─▼──────────┐            │
              │    │MEASUR- │ │STATE_FETCH_│            │
              │    │  ING   │ │    CODE    │            │
              │    └────┬───┘ └──────┬─────┘            │
              │         │           │                    │
              │   (PIC logout)  ┌───▼──────────┐        │
              │         │       │STATE_WAITING │        │
              │         │       └──────────────┘        │
              │         │                               │
              └─────────┴───────────────────────────────┘
                   Timeout (15s) → STATE_SLEEPING → Wake → IDLE
```

**Logika Tombol:**
- **Tombol 1 Short Click** → Navigasi kategori ke depan / Konfirmasi aksi
- **Tombol 1 Long Press (>800ms)** → Submit data berat ke server
- **Tombol 2 Short Click** → Navigasi kategori ke belakang

---

## 🔄 Alur Kerja Sistem

### Alur Lengkap Penimbangan Sampah dengan IoT

```
1. ESP32 boot → STATE_IDLE → menampilkan berat real-time di LCD

2. Tombol ditekan → cek koneksi WiFi
   ├── WiFi tidak ada → tampilkan pesan error di LCD → kembali ke IDLE
   └── WiFi tersedia → lanjut ke langkah 3

3. Cek session lama (STATE_CHECK_SESSION)
   ├── Kode masih valid & "paired" → langsung ke STATE_MEASURING
   └── Tidak valid / tidak ada → STATE_FETCH_CODE

4. Generate kode baru (STATE_FETCH_CODE)
   ├── Ambil daftar sub-kategori dari server
   └── Generate kode 4-digit acak (contoh: "A7B2")
   
5. STATE_WAITING — LCD tampilkan kode: "Kode: A7B2"

6. PIC buka Mobile App → Integrasi IoT → input "A7B2" → Hubungkan

7. Backend validasi kode → update status ke "paired"

8. ESP32 polling /api/iot/check-status/A7B2
   → status "paired" → masuk STATE_MEASURING → buzzer berbunyi panjang

9. PIC taruh sampah di timbangan
   → LCD tampilkan berat dan nama sub-kategori aktif

10. PIC navigasi sub-kategori dengan Tombol 1 / Tombol 2

11. Long press Tombol 1 → ESP32 kirim POST /api/iot/store-weight
    ├── Sukses → LCD "Data Terkirim!" → scale di-tare → siap timbang lagi
    └── Gagal (session invalid) → kembali ke STATE_FETCH_CODE

12. PIC selesai → Mobile App tekan "Logout dari Perangkat"
    → Backend hapus sesi
    → ESP32 deteksi status bukan "paired" → STATE_FETCH_CODE

13. Tidak ada aktivitas 15 detik → STATE_SLEEPING (LCD & LED mati)
    → Berat > 0.3kg atau tombol ditekan → bangun ke STATE_IDLE
```

---

## 📡 API Endpoints

### Public Routes (Tanpa Autentikasi)

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| `POST` | `/api/login` | Login PIC, mendapatkan Bearer token |
| `GET` | `/api/categories` | Daftar kategori sampah |
| `GET` | `/api/sub-categories/{category_id}` | Sub-kategori per kategori |
| `GET` | `/api/source-locations` | Daftar lokasi sumber sampah |
| `GET` | `/api/processed-waste` | Data jenis sampah olahan |
| `GET` | `/api/waste-out-methods` | Metode pembuangan sampah |
| `GET` | `/api/waste-subcategories` | Sub-kategori untuk IoT device |
| `GET` | `/api/waste-buyers` | Daftar pembeli sampah |
| `GET` | `/api/waste-destinations` | Daftar tujuan sampah keluar |
| `GET` | `/api/waste-b3-notifications` | Notifikasi peringatan sampah B3 |

### IoT Routes (Device-to-Server, Tanpa Auth)

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| `GET` | `/api/iot/generate-code` | ESP32 minta kode pairing baru |
| `GET` | `/api/iot/check-status/{code}` | ESP32 polling status pairing |
| `POST` | `/api/iot/store-weight` | ESP32 kirim data berat hasil timbang |

### Protected Routes (Wajib Bearer Token — Sanctum)

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| `GET` | `/api/user` | Data user yang sedang login |
| `POST` | `/api/logout` | Logout, invalidate token |
| `POST` | `/api/update-profile` | Update profil akun PIC |
| `POST` | `/api/change-password` | Ganti password |
| `GET` | `/api/dashboard-data` | Data statistik dashboard |
| `GET` | `/api/laporan-harian` | Laporan harian semua PIC |
| `GET` | `/api/laporan-harian/{id}` | Detail laporan harian |
| `GET` | `/api/waste-stocks` | Stok sampah saat ini |
| `GET` | `/api/riwayat-laporan` | Riwayat laporan PIC (personal) |
| `POST` | `/api/waste-entry` | Input sampah masuk (manual) |
| `POST` | `/api/iot/pair` | Mobile App pair dengan IoT device |
| `POST` | `/api/iot/unpair` | Mobile App logout dari IoT device |
| `POST` | `/api/processed-waste-data` | Input data sampah olahan |
| `POST` | `/api/waste-out` | Input data sampah keluar |
| `POST` | `/api/laporan-kendala` | Submit laporan kendala lapangan |
| `GET` | `/api/laporan-kendala/{id}` | Detail laporan kendala |
| `GET` | `/api/kategori-kendala` | Daftar kategori kendala |

---

## 🚀 Panduan Instalasi

### Prasyarat

Pastikan telah terinstall:

| Tool | Versi Minimum | Kegunaan |
|------|--------------|----------|
| PHP | >= 8.2 | Backend runtime |
| Composer | >= 2.x | PHP package manager |
| Node.js | >= 18.x | Frontend build tools |
| Flutter SDK | >= 3.11.5 | Mobile development |
| Dart SDK | >= 3.x | Dart runtime |
| PlatformIO | Latest | ESP32 firmware development |
| Git | Latest | Version control + submodule |
| Docker | Latest | Opsional, untuk containerization |

---

### Clone Repositori (dengan Submodules)

```bash
# Clone repositori utama beserta semua submodule
git clone --recurse-submodules https://github.com/aliffajriadi/WasteTrack.git

# Atau jika sudah clone tanpa --recurse-submodules:
git submodule update --init --recursive
```

---

### Setup Backend Web

```bash
cd web-digital-tracking-waste-system

# 1. Install dependency PHP
composer install

# 2. Salin file environment
cp .env.example .env

# 3. Generate application key
php artisan key:generate

# 4. Konfigurasi database di .env (lihat bagian Konfigurasi)

# 5. Jalankan migrasi database
php artisan migrate

# 6. (Opsional) Jalankan seeder data awal
php artisan db:seed

# 7. Install dependency Node.js
npm install

# 8. Build aset frontend
npm run build

# 9. Jalankan server development (semua service sekaligus)
composer run dev
```

Server akan berjalan di: `http://localhost:8000`

---

### Setup Aplikasi Mobile

```bash
cd mobile-digital-tracking-waste-system

# 1. Install dependency Flutter
flutter pub get

# 2. Konfigurasi base URL API
# Edit: lib/core/constants/api_constants.dart
# Ganti base URL dengan alamat server Anda

# 3. Pastikan ada emulator atau perangkat terhubung
flutter devices

# 4. Jalankan aplikasi
flutter run

# 5. Build APK release
flutter build apk --release
```

> ⚠️ **Penting:** Untuk pengembangan lokal dengan perangkat Android fisik, gunakan IP lokal mesin Anda (misalnya `http://192.168.1.10:8000`) bukan `http://localhost:8000`, karena perangkat fisik tidak dapat mengakses `localhost` komputer Anda.

---

### Setup Perangkat IoT

#### Langkah 1: Persiapkan Hardware

Rangkai komponen sesuai konfigurasi pin pada tabel di bagian [Perangkat IoT](#3--perangkat-iot-esp32).

#### Langkah 2: Konfigurasi Firmware

Buka `src/main.cpp` dan ubah bagian berikut:

```cpp
// === KONFIGURASI WIFI & API ===
const char* ssid     = "NAMA_WIFI_ANDA";
const char* password = "PASSWORD_WIFI_ANDA";
String baseUrl       = "https://domain-server-anda.com/api";
```

#### Langkah 3: Kalibrasi Load Cell

```
1. Pastikan timbangan kosong → catat raw value dari Serial Monitor
2. Taruh benda dengan berat diketahui (misal: 1 kg)
3. Catat raw value baru
4. Hitung: CALIBRATION_FACTOR = raw_value_benda / berat_benda_gram
5. Update nilai CALIBRATION_FACTOR di main.cpp
```

#### Langkah 4: Upload Firmware

```bash
# Buka proyek di VSCode dengan ekstensi PlatformIO

# Upload firmware ke ESP32
pio run --target upload

# Monitor output serial (baud rate: 115200)
pio device monitor --baud 115200
```

---

## ⚙️ Konfigurasi

### Konfigurasi Backend (`.env`)

```dotenv
APP_NAME=WasteTrack
APP_ENV=production
APP_KEY=base64:...   # Di-generate otomatis saat php artisan key:generate
APP_DEBUG=false
APP_URL=https://domain-anda.com

# Database (MySQL untuk production)
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=wastetrack
DB_USERNAME=root
DB_PASSWORD=your_password

# Database (SQLite untuk development)
# DB_CONNECTION=sqlite

# Session & Cache
SESSION_DRIVER=database
CACHE_STORE=database
QUEUE_CONNECTION=database
```

### Konfigurasi IoT (`src/main.cpp`)

```cpp
// WiFi & API
const char* ssid             = "SSID_WIFI";
const char* password         = "PASSWORD_WIFI";
String baseUrl               = "https://domain-anda.com/api";

// Timeout & Threshold
#define SLEEP_TIMEOUT_MS      15000  // 15 detik tidak aktif → sleep
#define BERAT_WAKE_THRESHOLD  0.3    // Berat > 0.3 kg → bangunkan dari sleep

// Kalibrasi Load Cell
#define CALIBRATION_FACTOR    1.0    // Sesuaikan setelah kalibrasi
```

---

## 🐳 Docker

Backend mendukung deployment via Docker menggunakan Nginx, PHP-FPM, MySQL, dan PHPMyAdmin:

```bash
cd web-digital-tracking-waste-system

# Jalankan untuk development
docker compose up -d

# Jalankan untuk production
docker compose -f docker-compose.prod.yml up -d

# Lihat log
docker compose logs -f

# Hentikan container
docker compose down
```

**Services Docker:**

| Service | Container Name | Port | Keterangan |
|---------|----------------|------|------------|
| PHP-FPM | `laravel_app` | — | Aplikasi Laravel |
| Nginx | `laravel_nginx` | `8000` | Web server |
| MySQL | `laravel_mysql` | `3306` | Database |
| PHPMyAdmin | `laravel_phpmyadmin` | `8080` | GUI manajemen DB |

**Akses setelah docker compose up:**
- Aplikasi web: `http://localhost:8000`
- PHPMyAdmin: `http://localhost:8080`

---

## 👥 Kontributor

Proyek ini dikembangkan sebagai **Proyek Berbasis Learning (PBL)**.

| Sub-Repositori | Link GitHub |
|----------------|-------------|
| 🌐 Web Backend (Laravel) | [aliffajriadi/web-digital-tracking-waste-system](https://github.com/aliffajriadi/web-digital-tracking-waste-system) |
| 📱 Mobile App (Flutter) | [aliffajriadi/mobile-digital-tracking-waste-system](https://github.com/aliffajriadi/mobile-digital-tracking-waste-system) |
| ⚙️ IoT Firmware (ESP32) | [aliffajriadi/iot-digital-tracking-waste-system](https://github.com/aliffajriadi/iot-digital-tracking-waste-system) |

---

<p align="center">
  <i>Dibuat dengan ❤️ untuk pengelolaan sampah yang lebih baik dan terdigitalisasi.</i>
</p>
