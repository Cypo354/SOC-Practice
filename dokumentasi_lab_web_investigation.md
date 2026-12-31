# Laporan Investigasi: Web Investigation Lab

**Kategori:** Network Forensics  
**Perangkat Lunak:** Wireshark, Browser (Google Chrome)  
**Tautan Pencapaian:** https://cyberdefenders.org/blueteam-ctf-challenges/achievements/Cypo354/web-investigation/

---

## 1. Informasi Laboratorium

| Parameter | Keterangan |
| :--- | :--- |
| **Nama Lab** | Web Investigation Lab – Network Forensics & Anomaly Detection (Wireshark) |
| **Deskripsi Lab** | Examine network traffic with Wireshark to investigate web server compromise, identify SQL injection, extract attacker credentials, and detect uploaded malware. |
| **Tujuan Analisis** | Menganalisis file `.pcap` untuk mengidentifikasi IP penyerang, pola eksploitasi web, dan data yang bocor. |

---

## 2. Skenario Investigasi

Sebagai analis keamanan siber di *Security Operations Center* (SOC) **BookWorld** (toko buku daring), Anda menerima peringatan otomatis terkait lonjakan tidak wajar pada kueri database dan penggunaan sumber daya server. Anomali tersebut mengindikasikan aktivitas berbahaya yang mengancam integritas data pelanggan serta sistem internal. Tujuan investigasi adalah mengungkap vektor serangan, menilai cakupan potensi kebocoran data, dan menentukan apakah penyerang memperoleh akses lebih lanjut ke sistem internal BookWorld.

---

## 3. Ringkasan Temuan Investigasi

| No. | Komponen Temuan | Detail / Nilai Artefak |
| :---: | :--- | :--- |
| 1 | **Alamat IP Penyerang** | `111.224.250.131` |
| 2 | **Asal IP (Geolokasi)** | Negara: China; Provinsi: Hebei; Kota: Shijiazhuang (`Shijazuang`); Koordinat: `38.0416` (38° 2' 29.76" N), `114.4781` (114° 28' 41.09" E) |
| 3 | **Endpoint Rentan** | `GET /search.php?search=` |
| 4 | **Payload Pengujian Celah** | `/search.php?search=book and 1=1` |
| 5 | **Payload Ekstraksi Database** | `/search.php?search=book' UNION ALL SELECT NULL, CONCAT(0x7178766271,JSON_ARRAYAGG(CONCAT_WS(0x7a76676a636b, schema_name)),0x7176706a71) FROM INFORMATION_SCHEMA.SCHEMATA-- -` |
| 6 | **Tabel Database yang Bocor** | `customer` |
| 7 | **Halaman Admin yang Ditemukan** | `/admin/login.php` |
| 8 | **Kredensial Login Admin** | Username: `admin` / Password: `admin123!` |
| 9 | **File Berbahaya yang Diunggah** | `NVri2vhp.php` |

---

## 4. Kronologi Ringkas Serangan

1. **Identifikasi Celah & SQL Injection:** Penyerang dari IP `111.224.250.131` (berlokasi di Shijiazhuang, Hebei, China) menemukan celah SQL Injection pada parameter pencarian `GET /search.php?search=` menggunakan payload uji `book and 1=1`.
2. **Ekstraksi Data Database:** Penyerang menggunakan kueri `UNION ALL SELECT` untuk mengekstrak skema database dan berhasil mendapatkan data dari tabel `customer`.
3. **Kompromi Panel Admin:** Penyerang menemukan halaman `/admin/login.php` dan berhasil melakukan login menggunakan kredensial `admin` / `admin123!`.
4. **Pengunggahan Malware:** Setelah memperoleh akses administrator, penyerang mengunggah file PHP berbahaya bernama `NVri2vhp.php`.

---
`#CyberDefenders #CyberSecurity #CyberRange #BlueTeam #InfoSec #SOC #SOCAnalyst #DFIR #CCD #CyberDefender`