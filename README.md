<div align="center">

# Smart Home IoT — Lampu Pintar

**Sistem kendali lampu pintar berbasis IoT menggunakan Wemos D1 Mini (ESP8266), Sinric Pro, dan Google Home.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PlatformIO](https://img.shields.io/badge/Build-PlatformIO-orange?logo=platformio)](https://platformio.org/)
[![Framework](https://img.shields.io/badge/Framework-Arduino-00979D?logo=arduino)](https://www.arduino.cc/)
[![Platform](https://img.shields.io/badge/Platform-ESP8266-E7352C)](https://www.espressif.com/en/products/socs/esp8266)
[![Sinric Pro](https://img.shields.io/badge/Cloud-Sinric%20Pro-blue)](https://sinric.pro/)

</div>

---

## Daftar Isi

- [Deskripsi](#deskripsi)
- [Fitur Utama](#fitur-utama)
- [Arsitektur Sistem](#arsitektur-sistem)
- [Alur Kerja Firmware](#alur-kerja-firmware)
- [Struktur Proyek](#struktur-proyek)
- [Komponen Hardware](#komponen-hardware)
- [Komponen Software & Dependencies](#komponen-software--dependencies)
- [Wiring & Pin Mapping](#wiring--pin-mapping)
- [Konfigurasi](#konfigurasi)
- [Instalasi & Upload](#instalasi--upload)
- [Penggunaan](#penggunaan)
- [Troubleshooting](#troubleshooting)
- [Lisensi](#lisensi)

---

## Deskripsi

Proyek ini adalah implementasi **Internet of Things (IoT)** untuk sistem kendali lampu pintar berbasis **Wemos D1 Mini (ESP8266)**. Sistem memungkinkan pengguna mengontrol beberapa channel lampu (relay) secara sinkron melalui tiga jalur:

1. **Google Home / Google Assistant** — kontrol suara dari mana saja.
2. **Aplikasi Sinric Pro** — kontrol jarak jauh melalui smartphone atau dashboard web.
3. **Saklar Fisik (Flip Switch / Tactile Button)** — kontrol manual langsung tanpa bergantung pada koneksi internet.

Perubahan status dari aplikasi/suara maupun saklar fisik akan disinkronkan dua arah dengan cloud Sinric Pro, dan status sistem ditampilkan secara real-time pada **LCD I2C 16x2**.

---

## Fitur Utama

| Fitur | Deskripsi |
| --- | --- |
| **Voice Control** | Kontrol lampu menggunakan perintah suara melalui Google Home / Google Assistant. |
| **Remote Control** | Kontrol ON/OFF dari mana saja melalui aplikasi Sinric Pro. |
| **Manual Control** | Dukungan saklar fisik (`flip switch` / `tactile button`) dengan debounce `250 ms`. |
| **Two-Way Sync** | Perubahan status via saklar fisik otomatis mengirim event ke Sinric Pro. |
| **LCD I2C 16x2** | Menampilkan status koneksi WiFi (`Connecting...`, `Connected!`), header `SMART HOME`, dan status lampu (`ON`/`OFF`). |
| **Auto Reconnect & No Sleep** | Mengaktifkan `WiFi.setAutoReconnect(true)` dan `WiFi.setSleepMode(WIFI_NONE_SLEEP)` untuk koneksi stabil. |
| **State Restoration** | Memulihkan status lampu terakhir dari server saat perangkat restart (`SinricPro.restoreDeviceStates(true)`). |
| **Multi-Device** | Mendukung banyak relay dan saklar melalui struktur `std::map<String, deviceConfig_t>`. |

---

## Arsitektur Sistem

```mermaid
flowchart LR
    subgraph User["Antarmuka Pengguna"]
        GH["Google Home /<br/>Google Assistant"]
        APP["Aplikasi<br/>Sinric Pro"]
        SW["Flip Switch<br/>(Saklar Fisik)"]
    end

    subgraph Cloud["Cloud"]
        SP["Sinric Pro Cloud"]
    end

    subgraph Device["Perangkat IoT"]
        MCU["Wemos D1 Mini<br/>(ESP8266)"]
        LCD["LCD I2C 16x2<br/>(0x27)"]
        RLY["Relay Module<br/>(5V 2-Channel)"]
    end

    subgraph Load["Beban AC"]
        LAMP["Lampu LED 220V<br/>(Lampu 1 & 2)"]
    end

    GH <-->|"Cloud Integration"| SP
    APP <-->|"Internet"| SP
    SP <-->|"WebSocket / WiFi"| MCU
    SW -->|"GPIO Input<br/>(INPUT_PULLUP)"| MCU
    MCU -->|"I2C (SDA/SCL)"| LCD
    MCU -->|"GPIO Output"| RLY
    RLY -->|"AC Switch (COM/NO)"| LAMP
```

---

## Alur Kerja Firmware

Diagram berikut menggambarkan alur eksekusi utama pada [src/main.cpp](src/main.cpp):

```mermaid
flowchart TD
    START(["Boot / Reset"]) --> S1["Serial.begin(115200)"]
    S1 --> S2["setupRelays() & setupFlipSwitches()"]
    S2 --> S3["setupWiFi()<br/>LCD: Connecting... -> Connected!"]
    S3 --> S4["setupSinricPro()<br/>Register callback & restoreDeviceStates(true)"]
    S4 --> LOOP["loop()<br/>LCD Row 0: SMART HOME"]

    LOOP --> H1["SinricPro.handle()<br/>Terima perintah cloud -> onPowerState()"]
    LOOP --> H2["handleFlipSwitches()<br/>Cek perubahan input (debounce 250 ms)"]

    H1 --> U1["Update state relay &<br/>tampilkan status di LCD"]
    H2 --> U2["Toggle relay & kirim<br/>sendPowerStateEvent() ke Sinric Pro"]

    U1 --> LOOP
    U2 --> LOOP
```

---

## Struktur Proyek

```text
project-smarthome-pio/
├── include/            # Header files (jika ada)
├── lib/                # Library lokal tambahan
├── src/
│   └── main.cpp        # Kode sumber utama firmware (ESP8266 + Sinric Pro + LCD)
├── test/               # Unit test (PlatformIO Test)
├── LICENSE             # Lisensi MIT
├── platformio.ini      # Konfigurasi board, platform, port, dan dependencies
└── README.md           # Dokumentasi proyek
```

---

## Komponen Hardware

| No | Komponen | Spesifikasi | Qty |
| :-: | --- | --- | :-: |
| 1 | Wemos D1 Mini | Mikrokontroler ESP8266 WiFi | 1 |
| 2 | Relay Module | 5V 2-Channel (Active Low) | 1 |
| 3 | LCD I2C | 16x2 Character Display (alamat `0x27`) | 1 |
| 4 | Breadboard | 830 point | 1 |
| 5 | Kabel Jumper | Male-to-Male / Male-to-Female | ~15 |
| 6 | Kabel USB | Micro USB (upload & power) | 1 |
| 7 | Adaptor USB | Charger 5V 1A | 1 |
| 8 | Fitting Lampu | Socket E27 | 2 |
| 9 | Lampu LED | 220V AC LED Bulb | 2 |
| 10 | Steker | AC Power Plug | 1 |
| 11 | Box Project | 3D Print Custom | 1 |

---

## Komponen Software & Dependencies

### Software

| Software | Keterangan | Tautan |
| --- | --- | --- |
| VS Code | Code Editor | [Download](https://code.visualstudio.com/) |
| PlatformIO | Build System & Library Manager | [Install](https://platformio.org/install/ide?install=vscode) |
| Sinric Pro | Platform IoT Cloud | [Daftar](https://sinric.pro/) |
| Google Home | Kontrol Suara & Smart Home App | [Info](https://home.google.com/) |

### Library Dependencies (`platformio.ini`)

Dikonfigurasi di [platformio.ini](platformio.ini) dan akan diunduh otomatis oleh PlatformIO:

- **`SinricPro`** — SDK cloud untuk kontrol perangkat Switch & sinkronisasi event.
- **`LiquidCrystal_I2C`** — Driver komunikasi I2C untuk layar LCD 16x2.
- **`ESP8266WiFi`** & **`Wire`** — Library bawaan framework Arduino ESP8266.

---

## Wiring & Pin Mapping

### Konfigurasi Pin pada `src/main.cpp`

Tabel berikut sesuai dengan konfigurasi aktual di [src/main.cpp](src/main.cpp):

| Fungsi | Komponen | GPIO | Label Wemos D1 Mini | Keterangan |
| --- | --- | :-: | :-: | --- |
| Relay 1 | Lampu 1 (`IN`) | `GPIO16` | `D0` | Output kontrol relay 1 |
| Flip Switch 1 | Saklar Fisik 1 | `GPIO0` | `D3` | `INPUT_PULLUP` (`activeLow = true`) |
| Relay 2 | Lampu 2 (`IN`) | `GPIO14` | `D5` | Output kontrol relay 2 |
| Flip Switch 2 | Saklar Fisik 2 | `GPIO4` | `D2` | `INPUT_PULLUP` (`activeLow = true`) |
| LCD I2C | `SDA` | `GPIO4` | `D2` | Jalur data I2C (default ESP8266) |
| LCD I2C | `SCL` | `GPIO5` | `D1` | Jalur clock I2C (default ESP8266) |
| Power | Relay & LCD `VCC` | — | `5V` | Catu daya 5V |
| Ground | Relay, LCD, Switch | — | `GND` | Referensi ground bersama |

> **Catatan Pin ESP8266:** `GPIO4` (`D2`) digunakan sebagai default `SDA` I2C sekaligus terdaftar sebagai `flipSwitchPIN` perangkat kedua di kode saat ini. Jika menggunakan LCD I2C dan dua saklar fisik secara bersamaan, disarankan memindahkan salah satu `flipSwitchPIN` ke pin GPIO kosong lainnya (misalnya `GPIO12`/`D6` atau `GPIO13`/`D7`) agar tidak terjadi konflik sinyal.

### Koneksi Sisi AC (Relay ke Lampu)

```text
Relay 1 (Lampu 1):
  COM  -->  Fasa / AC Live (Steker)
  NO   -->  Lampu 1 (Fitting E27)

Relay 2 (Lampu 2):
  COM  -->  Fasa / AC Live (Steker)
  NO   -->  Lampu 2 (Fitting E27)
```

> **PERINGATAN KESELAMATAN:** Listrik AC 220V berisiko fatal. Pastikan seluruh sambungan AC terisolasi dengan baik dan dalam kondisi tidak terhubung ke sumber listrik saat melakukan perakitan. Jika ragu, minta bantuan teknisi listrik.

---

## Konfigurasi

### 1. Siapkan Akun Sinric Pro

1. Daftar / login di [sinric.pro](https://sinric.pro/).
2. Buat perangkat baru dengan tipe **Switch** (misalnya 2 device untuk 2 lampu).
3. Catat **APP_KEY**, **APP_SECRET**, dan masing-masing **Device ID**.

### 2. Hubungkan ke Google Home

1. Buka aplikasi **Google Home**.
2. Pilih **+** → **Set up device** → **Works with Google**.
3. Cari **Sinric Pro**, lalu login menggunakan akun Sinric Pro Anda.

### 3. Sesuaikan Kredensial & Perangkat (`src/main.cpp`)

Edit bagian konfigurasi di [src/main.cpp](src/main.cpp):

```cpp
#define WIFI_SSID         "Nama_WiFi"
#define WIFI_PASS         "Password_WiFi"
#define APP_KEY           "your-app-key-here"
#define APP_SECRET        "your-app-secret-here"
```

Daftarkan `Device ID`, pin relay, pin saklar, dan mode `activeLow`:

```cpp
std::map<String, deviceConfig_t> devices = {
    // {deviceId, {relayPIN, flipSwitchPIN, activeLow}}
    {"your-device-id-1", {16, 0, true}},  // Relay 1 (GPIO16 / D0), Switch 1 (GPIO0 / D3)
    {"your-device-id-2", {14, 4, true}},  // Relay 2 (GPIO14 / D5), Switch 2 (GPIO4 / D2)
};
```

> **Opsional (Tactile Button):** Secara default firmware bekerja dalam mode **flip switch / toggle switch**. Jika Anda menggunakan push button (tactile button), tambahkan `#define TACTILE_BUTTON` di bagian atas `src/main.cpp`.

### 4. Sesuaikan Port Upload (`platformio.ini`)

Pada [platformio.ini](platformio.ini), port upload default disetel ke `COM3`:

```ini
[env:d1_mini]
platform = espressif8266
board = d1_mini
framework = arduino
monitor_speed = 115200
upload_port = COM3
lib_deps =
	SinricPro
	LiquidCrystal_I2C
```

Ubah `upload_port` sesuai port COM / serial Wemos D1 Mini pada komputer Anda (atau hapus baris tersebut agar PlatformIO mendeteksi otomatis).

---

## Instalasi & Upload

### Prasyarat

- **VS Code** dengan ekstensi **PlatformIO IDE** terpasang.
- **Driver USB-to-Serial** (umumnya CH340 untuk Wemos D1 Mini).

### Langkah-langkah

1. **Clone repository:**

   ```bash
   git clone https://github.com/username/project-smarthome-pio.git
   cd project-smarthome-pio
   ```

2. **Buka proyek di VS Code:**

   ```bash
   code .
   ```

3. **Build & upload firmware** (PlatformIO akan mengunduh dependencies otomatis pada build pertama):

   ```bash
   # Upload firmware via PlatformIO CLI
   pio run -t upload
   ```

   Atau gunakan tombol **Upload (→)** pada status bar PlatformIO di VS Code.

4. **Monitor Serial Output:**

   ```bash
   pio device monitor
   ```

   Baud rate default: `115200`.

---

## Penggunaan

- **Google Home / Google Assistant**
  - *"Hey Google, nyalakan lampu satu"*
  - *"Hey Google, matikan lampu dua"*
  - *"Hey Google, nyalakan semua lampu"*
- **Aplikasi Sinric Pro**
  - Buka aplikasi → pilih perangkat lampu → ketuk tombol **ON / OFF**.
- **Saklar Fisik**
  - Tekan/ubah posisi saklar untuk melakukan toggle lampu (`ON ↔ OFF`). Status akan otomatis dikirim ke Sinric Pro dan Google Home.

---

## Troubleshooting

| Masalah | Kemungkinan Penyebab & Solusi |
| --- | --- |
| **WiFi tidak terhubung** | Periksa `WIFI_SSID` dan `WIFI_PASS`. Pastikan router menggunakan jaringan **2.4 GHz** (ESP8266 tidak mendukung 5 GHz). |
| **LCD tidak menampilkan teks** | Periksa kabel `VCC`, `GND`, `SDA`, `SCL`. Sesuaikan potensiometer kontras di modul I2C atau coba alamat `0x3F` jika bukan `0x27`. |
| **Lampu terbalik (ON jadi OFF)** | Modul relay umumnya **active-low**. Pada `src/main.cpp`, tampilan LCD sudah menyesuaikan `state ? "OFF" : "ON"`; pastikan logika relay sesuai modul Anda. |
| **Relay tidak merespon** | Periksa wiring dan pastikan nilai `relayPIN` di `devices` sesuai dengan pin fisik pada Wemos D1 Mini. |
| **Google Home tidak merespon** | Pastikan integrasi **Sinric Pro** sudah terhubung di aplikasi Google Home dan perangkat berstatus online. |
| **Status tidak kembali setelah restart** | Pastikan `SinricPro.restoreDeviceStates(true)` dipanggil di dalam `setupSinricPro()`. |
| **Upload gagal / port tidak ditemukan** | Periksa nilai `upload_port` di [platformio.ini](platformio.ini) dan pastikan driver CH340 terinstal. |

### Debug Mode

`ENABLE_DEBUG` sudah aktif secara default di [src/main.cpp](src/main.cpp):

```cpp
#define ENABLE_DEBUG
```

Buka **Serial Monitor** pada baud rate `115200` untuk melihat log koneksi WiFi, IP address, dan event perubahan status perangkat.

---

## Lisensi

Proyek ini menggunakan lisensi **MIT License** — Copyright (c) 2024 Raka.

Lihat file [LICENSE](LICENSE) untuk detail lengkap.
