# Laporan Investigasi: XXE Infiltration Lab

**Kategori:** Network Forensics  
**Perangkat Lunak:** Wireshark, Browser (Google Chrome)  
**Tautan Pencapaian:** https://cyberdefenders.org/blueteam-ctf-challenges/achievements/Cypo354/xxe-infiltration/

---

## 1. Informasi Laboratorium

| Parameter | Keterangan |
| :--- | :--- |
| **Nama Lab** | XXE Infiltration Lab (Wireshark) |
| **Deskripsi Lab** | Analyze PCAP data using Wireshark to identify XXE vulnerabilities, extract compromised credentials, and detect web shell uploads for persistence. |
| **Tujuan Analisis** | Menganalisis file `.pcap` untuk mengidentifikasi serangan *XML External Entity* (XXE) Injection serta aktivitas pasca-eksploitasi oleh penyerang. |

---

## 2. Skenario Investigasi

Sebuah sistem peringatan otomatis mendeteksi pemrosesan data XML yang tidak wajar pada server, yang mengindikasikan potensi serangan **XXE (XML External Entity) Injection**. Kondisi ini menimbulkan kekhawatiran terhadap integritas data pelanggan dan sistem internal perusahaan sehingga memerlukan investigasi segera. Tugas analis adalah menganalisis berkas `.pcap` menggunakan perangkat analisis jaringan untuk mengidentifikasi bagaimana penyerang memperoleh akses serta tindakan yang dilakukan setelahnya.

---

## 3. Ringkasan Temuan Investigasi

| No. | Komponen Temuan | Detail / Nilai Artefak |
| :---: | :--- | :--- |
| 1 | **Alamat IP Penyerang** | `210.106.114.183` |
| 2 | **Alamat IP Korban** | `50.239.151.185` |
| 3 | **Port yang Dipindai Penyerang** | `80` (HTTP), `3306` (MySQL) |
| 4 | **File / Endpoint Rentan** | `/review/upload.php` |
| 5 | **File XML Berbahaya yang Tersisip** | `TheGreatGatsby.xml` (2x), `1984.xml`, `ToKillaMockingbird.xml`, `PrideandPrejudice.xml` |
| 6 | **File Sistem yang Diincar (XXE)** | `/etc/passwd`, `/var/www/html/index.php`, `/var/www/html/config.php` |
| 7 | **Kredensial Database Korban** | Username: `webuser` / Password: `Winter2024` |
| 8 | **Waktu Penyerang Login Database** | `2024-05-31 12:08` (UTC) |
| 9 | **File Web Shell Penyerang** | `booking.php` |

---

## 4. Kronologi Ringkas Serangan

1. **Pemindaian Port (Reconnaissance):** Penyerang dari IP `210.106.114.183` memindai host korban `50.239.151.185` dan mendeteksi port `80` serta `3306` terbuka.
2. **Eksploitasi XXE:** Penyerang mengeksploitasi endpoint `/review/upload.php` dengan menyisipkan beberapa file XML (`TheGreatGatsby.xml`, `1984.xml`, `ToKillaMockingbird.xml`, dan `PrideandPrejudice.xml`) untuk membaca file lokal server.
3. **Pencurian Kredensial & Akses Database:** Melalui pembacaan `/var/www/html/config.php`, kredensial database (`webuser` / `Winter2024`) terekspos dan digunakan penyerang untuk login ke database pada `2024-05-31 12:08`.
4. **Persistensi (Web Shell):** Penyerang mengunggah file web shell bernama `booking.php` untuk mempertahankan akses pada server korban.

---
`#CyberDefenders #CyberSecurity #CyberRange #BlueTeam #InfoSec #SOC #SOCAnalyst #DFIR #CCD #CyberDefender`