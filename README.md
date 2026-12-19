# 📡 ESP32 + NRF24L01 PA LNA — 2.4GHz RF Tester (No Solder Build)

> **⚠️ DISCLAIMER:** Proyek ini dibuat **hanya untuk keperluan edukasi, riset, dan pengujian pada perangkat milik sendiri**. Penulis tidak bertanggung jawab atas penyalahgunaan proyek ini.

---

## 🧰 Hardware yang Digunakan

| Komponen | Spesifikasi |
|---|---|
| Mikrokontroler | ESP32 WROOM-32 (38 pin) |
| RF Module | NRF24L01 **PA LNA** (dengan antena eksternal) |
| Koneksi | **Tanpa solder** — menggunakan breadboard + jumper wire |
| Power | USB 5V → ESP32 (3.3V onboard regulator) |
| Breadboard | Ukuran minimalnya menggunakan Half Size |
| Kapasitor *(opsional tapi direkomendasikan)* | 10µF – 100µF di pin VCC NRF24L01 |

---
  
## ⚡ GPIO & Module Pin Mapping

Fungsi setiap pin pada ESP32 WROOM-32 Development Board dan NRF24L01 PA LNA Module, beserta koneksi antar keduanya.

<div align="center">
  <img width="48%" height="237" alt="nRF24L01 PA LNA" src="https://github.com/user-attachments/assets/d3895b16-5150-4f4c-8ff7-10ad5655c76d" />
  &nbsp;
  <img width="48%" height="655" alt="ESP32 WROOM Pinout Reference" src="https://github.com/user-attachments/assets/98156416-65ef-4b2f-9cf8-99251382c9f1" />
</div>

  
---

## 🔌 Wiring (Tanpa Solder)

Gunakan **breadboard** dan **kabel jumper male-to-female** untuk menghubungkan NRF24L01 ke ESP32.

### Pinout NRF24L01 → ESP32 WROOM 38pin

#### VSPI (default)

| NRF24L01 Pin | ESP32 GPIO |
|---|---|
| VCC | 3.3V |
| GND | GND |
| CE | GPIO 22 |
| CSN / CS | GPIO 21 |
| SCK | GPIO 18 |
| MOSI | GPIO 23 |
| MISO | GPIO 19 |
| IRQ | *(tidak digunakan)* |

#### HSPI (alternatif / untuk 2 NRF)

| NRF24L01 Pin | ESP32 GPIO |
|---|---|
| CE | GPIO 16 |
| CSN / CS | GPIO 15 |
| SCK | GPIO 14 |
| MOSI | GPIO 13 |
| MISO | GPIO 12 |

> 💡 **Tips:** NRF24L01 PA LNA sangat sensitif terhadap noise power supply. Pasang kapasitor **10µF – 100µF** antara VCC dan GND NRF untuk stabilitas.

---

## ⚡ Cara Flash Firmware

Firmware menggunakan project open-source **Noisy Boy** oleh [smoochiee](https://github.com/smoochiee/Noisy-boy-esp32-Bluetooth-jammer).

### Metode 1 — Web Flasher (Termudah, Tanpa Install Apapun)

1. Buka browser **Chrome** atau **Microsoft Edge**
2. Kunjungi: [https://smoochiee.github.io/Noisy-boy-esp32-Bluetooth-jammer/flash](https://smoochiee.github.io/Noisy-boy-esp32-Bluetooth-jammer/flash)
3. Hubungkan ESP32 ke PC via USB
4. Klik **Connect** → pilih port COM ESP32
5. Klik **Flash** dan tunggu hingga selesai
6. Setelah flash selesai, **lepas kabel flasher / cabut USB lalu pasang kembali**

### Metode 2 — Manual (Arduino IDE / esptool)

1. Download file `.bin` dari [Releases](https://github.com/smoochiee/Noisy-boy-esp32-Bluetooth-jammer/releases)
2. Flash menggunakan `esptool.py`:
   ```bash
   esptool.py --chip esp32 --port COMx --baud 921600 write_flash 0x0 noisy_boy.bin
   ```
3. Install library yang dibutuhkan:
   - `RF24` library
   - `EZButton` library

---

## Result ESP32 - Wifi Deauther
<div align="center">
  <img width="40%" height="555" alt="ESP32 WROOM Pinout Reference" src="https://github.com/Hexamora/ESP32-Wifi-Jammer/blob/9ef2c6a696596140f972cf7445684b66702e55ba/Result_ESP32WROOM_Wifi_Jammer.jpeg" />
  &nbsp;
  <img width="40%" height="555" alt="nRF24L01 PA LNA" src="https://github.com/Hexamora/ESP32-Wifi-Jammer/blob/9ef2c6a696596140f972cf7445684b66702e55ba/Result_ESP32DevKit_Wifi_Jammer.jpeg" />
</div>

---

## 🚀 Cara Menggunakan

1. Setelah di-flash, ESP32 akan membuat **WiFi Access Point** sendiri
2. Hubungkan HP/laptop ke WiFi ESP32 dengan SSID: Noisyboy dan Pass: madapaka
3. Buka browser → akses **192.168.4.1**
4. Gunakan webserver interface untuk mengontrol fitur

---

## ✨ Fitur (dari firmware Noisy Boy)

- 📶 **Bluetooth Deauther** — set channel yang ingin di-attack
- 📡 **WiFi Deauther** — single target atau deauth all
- 🔬 **NRF24L01 Experiment Mode** — konfigurasi manual module
- 📊 **2.4GHz Spectrum Scanner** — scan aktivitas frekuensi
- ⚙️ **Pre-configured Attacks** — preset serangan siap pakai
- 🔁 **Dual NRF Support** — bisa pakai 1 atau 2 modul NRF sekaligus

---

## 📐 Catatan Teknis

- NRF24L01 bekerja di **frekuensi 2.4GHz** dengan 125 channel
- Bluetooth Classic: ~80 channel
- BLE: 40 channel
- WiFi: channel 1–14
- NRF24L01 **PA LNA** memiliki jangkauan lebih jauh dibanding versi biasa
- Saat Deauther aktif, ESP32 **akan terputus dari WiFi** yang sama (normal)
- Tested hingga **10 meter** pada Bluetooth 5.0 dan 5.3

---

## 📁 Referensi

- 🔗 Firmware: [smoochiee/Noisy-boy-esp32-Bluetooth-jammer](https://github.com/smoochiee/Noisy-boy-esp32-Bluetooth-jammer)
- 🔗 Versi sebelumnya: [smoochiee/Bluetooth-jammer-esp32](https://github.com/smoochiee/Bluetooth-jammer-esp32)
- 📖 RF24 Library: [nRF24/RF24](https://github.com/nRF24/RF24)

---

## 📷 Build

> *Build ini menggunakan breadboard tanpa solder — mudah dibongkar pasang dan aman untuk eksperimen.*

```
[ESP32 WROOM 38pin]
        |
   [Breadboard]
        |
[NRF24L01 PA LNA] ←→ [Antena 2.4GHz]
```

---

*Built for educational purposes only. Use responsibly.*
