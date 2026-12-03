# BUSINESS REQUIREMENTS DOCUMENT (BRD) & BLUEPRINT PROSES BISNIS
## APLIKASI JOSS MOBILE (JOMBANG ONE STOP SERVICE) - FASE 2

**Versi Dokumen:** 1.1 (Updated Blueprint & Penyelarasan Modul Final)  
**Tanggal Dokumen:** 3 Desember 2026  
**Dibuat Oleh:** Tim Pengembang & Tim Analis Sistem (Business Analyst) JOSS Mobile  
**Nama Aplikasi:** JOSS Mobile (Jombang One Stop Service Mobile)  
**Instansi Pemilik:** Dinas Komunikasi dan Informatika Kabupaten Jombang  

---

## RIWAYAT REVISI DOKUMEN

| Versi Dokumen | Tanggal | Penyusun Revisi | Keterangan Perubahan | Nomer Dokumen Revisi |
|---|---|---|---|---|
| 1.0 | 12 Oktober 2026 | Tim Analis Sistem & Solusi TI | Penyusunan draf final BRD, Proses Bisnis (As-Is & To-Be), Arsitektur Fitur, dan Blueprint Teknis JOSS Mobile Fase 2 | BRD-JOSS-MOB-2026-V1.0 |
| 1.1 | 3 Desember 2026 | Tim Analis Sistem & Pengembang | Penyelarasan final desain Figma & aturan bisnis: Registrasi e-KYC 3 langkah, Reset Password via link Keycloak, Modul E-Office ASN (Presensi Read-Only, Aktivitas, Verifikasi Khusus Kepala Bidang, TPP HTML Dinamis), Modul Presensi Non-ASN (Geofencing GPS & Swafoto), Modul Berita Daerah, Direktori POI + Google Maps, Button Telepon 112, dan Pusat Notifikasi | BRD-JOSS-MOB-2026-V1.1 |

> [!WARNING]
> **Panduan Change Request (Perubahan Tengah Jalan):** Jika terdapat penyesuaian fungsionalitas, parameter API, atau regulasi pasca-kickoff, naikkan nomor versi dokumen di atas. Pada bab proses bisnis/aturan yang terdampak, sematkan penanda khusus seperti `🆕 [UPDATE v1.1 - Judul Perubahan]` guna mempermudah pelacakan implementasi oleh tim pengembang dan verifikasi QA.

---

## DAFTAR ISI
- [RIWAYAT REVISI DOKUMEN](#riwayat-revisi-dokumen)
- [1. LATAR BELAKANG](#1-latar-belakang)
- [2. TUJUAN PENYUSUNAN BRD](#2-tujuan-penyusunan-brd)
  - [2.1. Acuan Kebutuhan Bisnis Pengembangan Aplikasi](#21-acuan-kebutuhan-bisnis-pengembangan-aplikasi)
  - [2.2. Dasar Penyusunan SRS dan Pengembangan Teknis](#22-dasar-penyusunan-srs-dan-pengembangan-teknis)
- [3. RUANG LINGKUP DOKUMEN](#3-ruang-lingkup-dokumen)
  - [3.1. Batasan Fungsional & Pembagian Tanggung Jawab Deliverables](#31-batasan-fungsional--pembagian-tanggung-jawab-deliverables)
  - [3.2. Batasan Implementasi Teknis](#32-batasan-implementasi-teknis)
- [4. DASAR HUKUM DAN KEBIJAKAN](#4-dasar-hukum-dan-kebijakan)
  - [4.1. Regulasi Nasional](#41-regulasi-nasional)
  - [4.2. Regulasi Daerah](#42-regulasi-daerah)
  - [4.3. Standar Teknis dan Keamanan](#43-standar-teknis-dan-keamanan)
- [5. PROFIL LAYANAN](#5-profil-layanan)
- [6. DESKRIPSI SINGKAT APLIKASI](#6-deskripsi-singkat-aplikasi)
  - [6.1. Peran Fungsional Aplikasi](#61-peran-fungsional-aplikasi)
- [7. PEMANGKU KEPENTINGAN (STAKEHOLDER)](#7-pemangku-kepentingan-stakeholder)
- [8. KONDISI EKSISTING (AS-IS)](#8-kondisi-eksisting-as-is)
  - [8.1. Alur Layanan Saat Ini](#81-alur-layanan-saat-ini)
  - [8.2. Permasalahan yang Terjadi](#82-permasalahan-yang-terjadi)
- [9. PROSES BISNIS YANG DIUSULKAN (TO-BE)](#9-proses-bisnis-yang-diusulkan-to-be)
  - [9.1. Alur Layanan Setelah Digitalisasi](#91-alur-layanan-setelah-digitalisasi)
  - [9.2. Perubahan Signifikan dari Kondisi Eksisting](#92-perubahan-signifikan-dari-kondisi-eksisting)
- [10. DIAGRAM PROSES BISNIS & BLUEPRINT ALUR](#10-diagram-proses-bisnis--blueprint-alur)
  - [10.1. Use Case Diagram](#101-use-case-diagram)
  - [10.2. Alur Proses Pendaftaran Warga & Unggah Dokumen KYC](#102-alur-proses-pendaftaran-warga--unggah-dokumen-kyc)
  - [10.3. Alur Proses Autentikasi Terpusat SSO Keycloak & Refresh Token](#103-alur-proses-autentikasi-terpusat-sso-keycloak--refresh-token)
  - [10.4. Alur Proses Akses Katalog Layanan & In-App Webview SSO Bypass Gateway](#104-alur-proses-akses-katalog-layanan--in-app-webview-sso-bypass-gateway)
  - [10.5. Alur Proses Notifikasi Terpadu (FCM Push & Pusat Notifikasi)](#105-alur-proses-notifikasi-terpadu-fcm-push--pusat-notifikasi)
  - [10.6. Alur Verifikasi & Pengesahan Status KYC Warga](#106-alur-verifikasi--pengesahan-status-kyc-warga)
  - [10.7. Alur Proses Modul E-Office ASN (Khusus Pegawai)](#107-alur-proses-modul-e-office-asn-khusus-pegawai)
  - [10.8. Alur Proses Modul Berita Daerah ("Kabar Jombang")](#108-alur-proses-modul-berita-daerah-kabar-jombang)
  - [10.9. Alur Proses Modul Direktori Point-of-Interest (POI) & Google Maps](#109-alur-proses-modul-direktori-point-of-interest-poi--google-maps)
  - [10.10. Alur Proses Modul BUTTON TELEPON (Call Center 112)](#1010-alur-proses-modul-button-telepon-call-center-112)
  - [10.11. Alur Proses Lupa & Reset Kata Sandi via Tautan Email Keycloak](#1011-alur-proses-lupa--reset-kata-sandi-via-tautan-email-keycloak)
  - [10.12. Alur Proses Modul Presensi Non-ASN (Geofencing GPS & Swafoto)](#1012-alur-proses-modul-presensi-non-asn-geofencing-gps--swafoto)
- [11. TUJUAN PENGEMBANGAN APLIKASI](#11-tujuan-pengembangan-aplikasi)
  - [11.1. Tujuan Strategis](#111-tujuan-strategis)
  - [11.2. Tujuan Operasional](#112-tujuan-operasional)
- [12. MANFAAT PENGEMBANGAN](#12-manfaat-pengembangan)
  - [12.1. Manfaat Bagi Masyarakat](#121-manfaat-bagi-masyarakat)
  - [12.2. Manfaat Bagi ASN dan Perangkat Daerah (OPD)](#122-manfaat-bagi-asn-dan-perangkat-daerah-opd)
  - [12.3. Manfaat Bagi Pimpinan Daerah & Tata Kelola SPBE](#123-manfaat-bagi-pimpinan-daerah--tata-kelola-spbe)
- [13. IDENTIFIKASI & DAFTAR KEBUTUHAN SISTEM](#13-identifikasi--daftar-kebutuhan-sistem)
  - [13.1. Pemetaan Pekerjaan Utama: Tim Pengembang MBO (Konsultan)](#131-pemetaan-pekerjaan-utama-tim-pengembang-mbo-konsultan)
  - [13.2. Pemetaan Tugas Rumah (PR): Tim Programmer Diskominfo Kabupaten Jombang](#132-pemetaan-tugas-rumah-pr-tim-programmer-diskominfo-kabupaten-jombang)
  - [13.3. Matriks Kebutuhan Fungsional Lengkap (FR-01 s/d FR-30)](#133-matriks-kebutuhan-fungsional-lengkap-fr-01-sd-fr-30)
- [14. ATURAN BISNIS (BUSINESS RULES)](#14-aturan-bisnis-business-rules)
  - [14.1. Aturan Identitas, Akun & Registrasi KYC](#141-aturan-identitas-akun--registrasi-kyc)
  - [14.2. Aturan Keamanan Sesi, Token & Enkripsi Kredensial](#142-aturan-keamanan-sesi-token--enkripsi-kredensial)
  - [14.3. Aturan Akses Katalog & SSO In-App WebView Bypass](#143-aturan-akses-katalog--sso-in-app-webview-bypass)
  - [14.4. Aturan Penyiaran Notifikasi & Kanal Pengaduan](#144-aturan-penyiaran-notifikasi--kanal-pengaduan)
  - [14.5. Aturan Bisnis Modul E-Office ASN (Khusus Pegawai)](#145-aturan-bisnis-modul-e-office-asn-khusus-pegawai)
  - [14.6. Aturan Bisnis Modul Berita, POI & Button Telepon 112](#146-aturan-bisnis-modul-berita-poi--button-telepon-112)
- [15. JENIS PENGGUNA](#15-jenis-pengguna)
- [16. HAK AKSES PENGGUNA](#16-hak-akses-pengguna)
- [17. JENIS DATA YANG DIKELOLA](#17-jenis-data-yang-dikelola)
- [18. PENGELOLAAN DATA PRIBADI (PRIVACY MANAGEMENT)](#18-pengelolaan-data-pribadi-privacy-management)
  - [18.1. Komitmen Perlindungan Data Pribadi](#181-komitmen-perlindungan-data-pribadi)
  - [18.2. Lingkup Data yang Dikelola](#182-lingkup-data-yang-dikelola)
  - [18.3. Prinsip Pemrosesan Data](#183-prinsip-pemrosesan-data)
  - [18.4. Keamanan & Konfidensialitas](#184-keamanan--konfidensialitas)
- [19. INTEGRASI DATA DAN SISTEM](#19-integrasi-data-dan-sistem)
  - [19.1. Integrasi Sistem Internal Pemkab Jombang](#191-integrasi-sistem-internal-pemkab-jombang)
  - [19.2. Integrasi Eksternal & Layanan Pihak Ketiga](#192-integrasi-eksternal--layanan-pihak-ketiga)
- [20. DAMPAK TERHADAP SDM & PROGRAM ALIH PENGETAHUAN (TOT)](#20-dampak-terhadap-sdm--program-alih-pengetahuan-tot)
  - [20.1. Dampak Terhadap SDM Aparatur](#201-dampak-terhadap-sdm-aparatur)
  - [20.2. Peningkatan Efisiensi Kerja Operasional](#202-peningkatan-efisiensi-kerja-operasional)
  - [20.3. Transformasi Peran & Tanggung Jawab](#203-transformasi-peran--tanggung-jawab)
  - [20.4. Program Transfer Knowledge & Evaluasi Teknis Mandiri](#204-program-transfer-knowledge--evaluasi-teknis-mandiri)
- [21. DAMPAK TERHADAP REGULASI DAN STANDAR OPERASIONAL PROSEDUR (SOP)](#21-dampak-terhadap-regulasi-dan-standar-operasional-prosedur-sop)
- [22. ANALISIS RISIKO BISNIS DAN MITIGASI](#22-analisis-risiko-bisnis-dan-mitigasi)
- [23. KRITERIA KEBERHASILAN (KEY PERFORMANCE INDICATORS)](#23-kriteria-keberhasilan-key-performance-indicators)
- [24. KESIMPULAN DAN REKOMENDASI](#24-kesimpulan-dan-rekomendasi)
  - [24.1. Kesimpulan Eksekutif](#241-kesimpulan-eksekutif)
  - [24.2. Rekomendasi Taktis & Strategis](#242-rekomendasi-taktis--strategis)
- [25. PENUTUP](#25-penutup)

---

## 1. LATAR BELAKANG

Penyelenggaraan Sistem Pemerintahan Berbasis Elektronik (SPBE) di lingkungan Pemerintah Kabupaten Jombang menuntut transformasi digital yang berfokus pada integrasi, kemudahan akses, dan perlindungan data terpadu bagi masyarakat dan aparatur sipil negara. Saat ini, berbagai Organisasi Perangkat Daerah (OPD) di Kabupaten Jombang telah membangun inovasi aplikasi layanan publik berbasis web secara mandiri (seperti portal kependudukan Dukcapil, perizinan, perpajakan daerah/PBB, hingga sistem kepegawaian Simpeg).

Meskipun pada Fase 1 telah diinisiasi portal web JOSS (*Jombang One Stop Service*) dan mesin Single Sign-On (SSO) berbasis Keycloak, penetrasi pemanfaatan layanan di tingkat masyarakat masih menghadapi berbagai kendala:
1. **Fragmentasi Akses dan Friksi Autentikasi:** Masyarakat masih harus menghafal banyak tautan situs web OPD dan berulang kali melakukan pendaftaran serta mengingat kombinasi *username* dan *password* yang berbeda-beda.
2. **Ketiadaan Saluran Mobile Terintegrasi (Cross-Platform Native Experience):** Sebagian besar masyarakat Kabupaten Jombang mengakses internet melalui telepon pintar (*smartphone* Android dan iOS), sedangkan akses via browser peramban desktop kerap terkendala adaptasi antarmuka yang kurang responsif.
3. **Keterbatasan Saluran Komunikasi Real-Time:** Warga belum mendapatkan pemberitahuan seketika (*push notification*) terkait status permohonan layanan, jadwal pelayanan jemput bola, maupun pengumuman gawat darurat daerah langsung ke perangkat genggam.
4. **Verifikasi Identitas Digital yang Belum Baku:** Diperlukan mekanisme pendaftaran terstruktur yang dilengkapi validasi *Know Your Customer* (KYC digital melalui verifikasi NIK, foto KTP, dan swafoto wajah) guna menjamin validitas pemohon layanan publik tanpa harus datang langsung secara fisik ke kantor dinas.

Oleh karena itu, pembangunan aplikasi **JOSS Mobile (Fase 2)** menjadi inisiatif strategis yang mendesak. JOSS Mobile dirancang sebagai *Super-App* gerbang tunggal (*Single Window*) yang mengintegrasikan seluruh layanan publik OPD Kabupaten Jombang di bawah satu identitas digital terverifikasi berbasis Keycloak SSO, arsitektur *Clean Architecture* Flutter, serta gerbang *In-App WebView SSO Bypass*.

---

## 2. TUJUAN PENYUSUNAN BRD

Dokumen *Business Requirements Document* (BRD) ini disusun sebagai cetak biru resmi yang merinci kebutuhan bisnis, operasional, fungsional, dan arsitektural dari aplikasi JOSS Mobile.

### 2.1. Acuan Kebutuhan Bisnis Pengembangan Aplikasi
Dokumen ini berfungsi sebagai:
1. **Penetapan Sasaran Strategis:** Menyelaraskan visi pimpinan Pemerintah Kabupaten Jombang dan Dinas Komunikasi dan Informatika dalam mewujudkan ekosistem digital Satu Pintu.
2. **Penyelarasan Ekspektasi Stakeholder:** Menjadi landasan persetujuan bersama antara Diskominfo Kabupaten Jombang, OPD penyedia layanan, pemangku kepentingan administratif, serta tim teknis pengembang.
3. **Pengendalian Ruang Lingkup (*Scope Management*):** Mengunci batasan fungsionalitas dan jadwal rilis kerja agar tidak terjadi perluasan cakupan yang tidak terkendali (*scope creep*).

### 2.2. Dasar Penyusunan SRS dan Pengembangan Teknis
Bagi tim arsitek perangkat lunak, *lead developer*, dan analis kualitas (QA), dokumen ini menjadi acuan definitif dalam:
1. Penyusunan dokumen teknis *Software Requirements Specification* (SRS) dan *System Architecture Document* (SAD).
2. Perancangan skema kontrak API (RESTful endpoints), model data DTO, serta alur penanganan state pada BLoC.
3. Pembuatan skenario pengujian fungsional (*User Acceptance Testing* / UAT) serta audit kepatuhan keamanan informasi.

---

## 3. RUANG LINGKUP DOKUMEN

### 3.1. Batasan Fungsional & Pembagian Tanggung Jawab Deliverables

Sesuai dengan kesepakatan pembagian tugas kerja (*Responsibility Assignment Matrix*):

#### A. Lingkup Pekerjaan Utama Tim Pengembang MBO (Konsultan):
Mengacu pada spesifikasi kesenjangan arsitektur mobile pada berkas [FITUR_DAN_API.md](file:///d:/sso_jos/FITUR_DAN_API.md):
1. **Rancang Bangun Flutter Mobile App:** Membangun antarmuka dan *business logic* berbasis *Clean Architecture* dan *BLoC Pattern* untuk Android dan iOS.
2. **Autentikasi SSO Keycloak Terpusat:** Integrasi alur login OAuth 2.0 ROPC grant (`sso-v2.jombangkab.go.id`), auto-login, auto-refresh token, profil akun, dan logout.
3. **Pendaftaran Warga & e-KYC 3 Tahap `🆕 [UPDATE v1.1]`:** Formulir 3 langkah (Langkah 1: Data diri, kontak WA `+62`/`08` & kata sandi; Langkah 2: Alamat cascading; Langkah 3: Unggah berkas KTP & Selfie + persetujuan S&K) serta integrasi multipart ke `micro-joss-daftar`.
4. **Cascading Master Wilayah:** Integrasi API wilayah bertingkat dari `micro-wilayah-administratif` (Provinsi $\rightarrow$ Kabupaten $\rightarrow$ Kecamatan $\rightarrow$ Kelurahan).
5. **Katalog Layanan & Pelacak Akses:** Integrasi direktori menu dan kategori dari `micro-joss-menu`, pencarian real-time, dan pencatatan metrik klik via `POST /counter`.
6. **In-App WebView SSO Gateway:** Wadah peramban aman (`flutter_inappwebview`) dengan injeksi token otomatis (`/mobile?token=<access_token>`) saat `authBypassMobile == true`.
7. **Penerima Push & Pusat Notifikasi `🆕 [UPDATE v1.1]`:** Integrasi Firebase Messaging (FCM Dual-Mode: Broadcast & Personal), penanganan *high importance channel* lokal, pengelompokan riwayat tanggal, serta tombol aksi berkas (`Bukti Pengambilan`, `Unduh PDF`, `Lihat Berkas`).
8. **Modul E-Office ASN (Khusus Pegawai) `🆕 [UPDATE v1.1]`:** Antarmuka khusus pegawai (`ROLE_ASN`) mencakup Presensi (*Read-Only* histori & rekap), Aktivitas (input/ubah/hapus & detail RHK), Verifikasi Aktivitas (khusus **Kepala Bidang/Atasan**; *disabled* untuk Staff), dan TPP (render **HTML dinamis** dari respons API Jombang).
9. **Modul Presensi Non-ASN (Geofencing GPS & Swafoto) `🆕 [UPDATE v1.1]`:** Antarmuka khusus Tenaga Kerja Non-ASN (`ROLE_NON_ASN`) di kategori *Kepegawaian* mencakup peta lokasi GPS real-time, validasi geofencing radius kantor, proteksi *Anti-Fake GPS* & *Anti-Root*, swafoto *clock-in* / *clock-out* beserta pratinjau, serta rekap riwayat presensi.
9. **Modul Publik Daerah (Berita, Direktori POI & Button Telepon 112) `🆕 [UPDATE v1.1]`:** Feeds berita resmi *Kabar Jombang* lengkap dengan pencarian & filter tanggal/jenis, peta interaktif POI beserta navigasi langsung ke Google Maps (*Rute ke Sana*), serta tombol darurat *Call 112* dengan dialog konfirmasi sebelum membuka dialer OS.
10. **Keamanan Perangkat Keras:** Enkripsi kredensial pada Android KeyStore / iOS Keychain via `flutter_secure_storage` serta pengaburan rahasia klien Keycloak via `envied`.
11. **Alih Pengetahuan (ToT):** Pelaksanaan transfer of knowledge teknis kepada tim programmer Diskominfo Jombang.

#### B. Lingkup Prasyarat & Tugas Rumah (PR) Tim Programmer Diskominfo Jombang:
Mengacu pada hasil isian kuesioner oleh Kabid Aptika:
1. **Penyediaan Backend API E-Office:** Menyediakan REST API presensi, catatan aktivitas, input tugas harian, approval bawahan, dan rincian TPP bulanan ASN.
2. **Penyediaan Backend Dispatcher Notifikasi:** Menyiapkan database relasi user-to-device token dan modul backend pengirim notifikasi dari server Pemkab ke Firebase FCM.
3. **Penyediaan Data Master Kontak Darurat:** Menyiapkan daftar nomor Call Center 112 Jombang Siaga, RSUD, Damkar, BPBD, dan hotline dinas untuk fitur Button Telepon.
4. **Penyediaan Endpoint REST API Berita Daerah:** Membuka endpoint JSON berita resmi dari portal `jombangkab.go.id`.
5. **Penyediaan Master Data Point-of-Interest (POI):** Menyediakan database fasilitas publik dan objek wisata (nama, alamat, koordinat GPS, foto).
6. **Penyesuaian Aplikasi Web Eksisting OPD:** Mengaktifkan rute penangkap `/mobile?token=...` pada web E-Office, E-Monev, E-Cloud, dan Talenta.
7. **Sinkronisasi User Mapping di Database OPD:** Menambahkan kolom `keycloak_id` pada tabel user di database lokal aplikasi masing-masing OPD.
8. **Akun Toko Aplikasi Instansi:** Menyelesaikan pendaftaran dan verifikasi akun Google Play Console & Apple Developer Program atas nama Pemkab Jombang.

*Pengecualian (Out-of-Scope pada Tim MBO):* Tim Pengembang MBO tidak memprogram ulang database internal masing-masing aplikasi OPD dari nol, melainkan menjembataninya melalui integrasi katalog, API gateway, dan WebView SSO terenkripsi.

### 3.2. Batasan Implementasi Teknis
1. **Teknologi Klien:** *Cross-platform framework* Flutter (Dart) dengan arsitektur *Clean Architecture* dan *BLoC Pattern*.
2. **Dukungan Sistem Operasi:** Android versi 8.0 (Oreo / API Level 26) ke atas dan Apple iOS versi 13.0 ke atas.
3. **Penyimpanan Kredensial:** *Hardware-backed secure storage* (KeyStore pada Android dan Keychain pada iOS).
4. **Alih Pengetahuan (Transfer of Knowledge / ToT):** Pelaksanaan pelatihan teknis komprehensif (source code Flutter, arsitektur Keycloak, FCM, dan deployment) serta evaluasi kompetensi mandiri bagi tim internal programmer Diskominfo Jombang.

---

## 4. DASAR HUKUM DAN KEBIJAKAN

Pengembangan dan operasionalisasi JOSS Mobile berlandaskan pada regulasi dan standar kebijakan berikut:

### 4.1. Regulasi Nasional
1. **Undang-Undang Nomor 27 Tahun 2022** tentang Pelindungan Data Pribadi (UU PDP).
2. **Undang-Undang Nomor 1 Tahun 2024** tentang Perubahan Kedua atas UU Nomor 11 Tahun 2008 tentang Informasi dan Transaksi Elektronik (UU ITE).
3. **Peraturan Presiden Nomor 95 Tahun 2018** tentang Sistem Pemerintahan Berbasis Elektronik (SPBE).
4. **Peraturan Presiden Nomor 39 Tahun 2019** tentang Satu Data Indonesia.
5. **Peraturan Menteri Pendayagunaan Aparatur Negara dan Reformasi Birokrasi Nomor 59 Tahun 2020** tentang Pedoman Evaluasi SPBE.

### 4.2. Regulasi Daerah
1. **Peraturan Bupati Jombang Nomor 61 Tahun 2021** tentang Penyelenggaraan Sistem Pemerintahan Berbasis Elektronik di Lingkungan Pemerintah Kabupaten Jombang.
2. **Kerangka Acuan Kerja (KAK) Pengembangan Aplikasi JOSS Mobile (Fase 2)** pada Dinas Komunikasi dan Informatika Kabupaten Jombang Tahun Anggaran 2026.

### 4.3. Standar Teknis dan Keamanan
1. **Peraturan Badan Siber dan Sandi Negara (BSSN) Nomor 4 Tahun 2021** tentang Pedoman Manajemen Keamanan Informasi SPBE dan Standar Penanganan Insiden Siber (CSIRT).
2. **Standar Keamanan OWASP Mobile Application Security Verification Standard (MASVS)** untuk perlindungan penyimpanan lokal, lalu lintas jaringan HTTPS (TLS 1.3), dan pencegahan manipulasi biner.

---

## 5. PROFIL LAYANAN

* **Nama Layanan:** JOSS Mobile (*Jombang One Stop Service Mobile*)
* **Pemilik Layanan (Service Owner):** Pemerintah Kabupaten Jombang
* **Unit Kerja Pengelola:** Dinas Komunikasi dan Informatika (Diskominfo) Kabupaten Jombang
* **Pejabat Pembuat Komitmen (PPK):** R. Witcaksono Setyo Putro (Kepala Bidang Aplikasi Informatika Diskominfo Kabupaten Jombang)
* **Lokasi Implementasi:** Wilayah Administratif Kabupaten Jombang, Jawa Timur
* **Kategori Layanan:** Portal Layanan Publik Terpadu & Administrasi Pemerintahan (G2C - *Government to Citizen*, G2E - *Government to Employee*, G2B - *Government to Business*)
* **Sumber Pendanaan:** Anggaran Pendapatan dan Belanja Daerah (APBD) Kabupaten Jombang TA 2026

---

## 6. DESKRIPSI SINGKAT APLIKASI

**JOSS Mobile** adalah aplikasi portal cerdas satu pintu (*One-Stop Digital Portal*) berbasis mobile untuk masyarakat dan aparatur sipil negara di Kabupaten Jombang. Aplikasi ini berfungsi sebagai gerbang tunggal identitas digital yang menyatukan katalog layanan publik OPD, verifikasi identitas warga (e-KYC), pengumuman resmi daerah, serta akses langsung ke aplikasi web pemerintahan daerah tanpa perlu mengingat banyak akun melalui integrasi *Single Sign-On* (SSO Keycloak).

### 6.1. Peran Fungsional Aplikasi
1. **Identity & Authentication Provider:** Menjadi instrumen autentikasi terpusat yang aman dengan dukungan OAuth 2.0, manajemen token terenkripsi, dan integrasi data profil ASN/Masyarakat.
2. **Digital Citizen Hub:** Menyediakan fasilitas pendaftaran akun warga, verifikasi identitas kependudukan digital, serta pelacakan status validasi data.
3. **Service Aggregator & Discovery:** Mengonsolidasikan puluhan layanan sektoral OPD (Administrasi Kependudukan, Kesehatan, Perpajakan, Perizinan, Pengaduan, dll.) ke dalam direktori terstruktur dan pencarian instan.
4. **Seamless Gateway (SSO Bypass):** Membuka aplikasi web berbasis domain Pemerintah Kabupaten Jombang di dalam wadah *In-App WebView* yang secara otomatis menyuntikkan token otorisasi pengguna.
5. **Government-to-Citizen Broadcaster:** Menyampaikan informasi kedinasan, siaran pers pimpinan daerah, serta notifikasi individual secara cepat dan aman melalui *push notification*.

---

## 7. PEMANGKU KEPENTINGAN (STAKEHOLDER)

| No | Stakeholder | Peran Utama | Kepentingan & Ekspektasi |
|:---:|---|---|---|
| 1 | **Pimpinan Daerah (Bupati & Sekda Jombang)** | Pembina Kebijakan & Sponsor Utama | Mewujudkan tata kelola SPBE modern, meningkatkan indeks kepuasan publik, serta memiliki instrumen komunikasi cepat dengan warga. |
| 2 | **Diskominfo Kab. Jombang (Bidang Aptika)** | Pengelola Teknis & *Service Owner* | Menjaga kestabilan infrastruktur server SSO, mengelola pendaftaran akun, mengawasi integrasi API, dan mengelola rilis aplikasi mobile. PPK: Bapak R. Witcaksono Setyo Putro. |
| 3 | **Tim Programmer Diskominfo (Sdr. Irfan & Tim)** | Pelaksana Teknis Internal (Backend & DB) | Menuntaskan Tugas Rumah (PR): menyediakan backend API E-Office, push notifikasi, kontak darurat 112, feed berita daerah, master POI, dan sinkronisasi database OPD. |
| 4 | **Diskominfo Kab. Jombang (Bidang IKP)** | Pengelola Konten & Informasi Daerah | Mendistribusikan berita resmi daerah, siaran pers, dan banner pengumuman agenda pembangunan ke pengguna aplikasi. |
| 5 | **Perangkat Daerah (OPD) Pemkab Jombang** | Penyedia Layanan Sektoral (Service Providers) | Memperoleh saluran distribusi digital mobile dan menyesuaikan web eksisting agar mendukung integrasi SSO bypass `/mobile?token=...`. |
| 6 | **Masyarakat Kabupaten Jombang** | Pengguna Akhir Publik (*Citizen End-User*) | Kemudahan mengakses layanan publik kapan saja dan di mana saja, bebas antrean, satu akun untuk semua urusan, dan kepastian perlindungan privasi. |
| 7 | **Pegawai / ASN Pemkab Jombang** | Pengguna Internal (*Internal Employee*) | Kemudahan mengakses modul kepegawaian E-Office native, presensi, aktivitas, dan layanan internal kedinasan dengan otorisasi NIP otomatis. |
| 8 | **Tim Pengembang MBO (Konsultan)** | Pelaksana Pengembangan Inti Mobile & ToT | Merealisasikan seluruh arsitektur mobile Flutter di [FITUR_DAN_API.md](file:///d:/sso_jos/FITUR_DAN_API.md), menyelesaikan integrasi API, memfasilitasi publikasi store, dan mentransfer pengetahuan teknis. |
| 9 | **Jombangkab-CSIRT & Tim Keamanan Informasi** | Pengawas Keamanan Siber | Menjamin kerahasiaan data kependudukan, pengujian penetrasi (*penetration test*), dan pemenuhan regulasi UU PDP. |

---

## 8. KONDISI EKSISTING (AS-IS)

### 8.1. Alur Layanan Saat Ini
Pada kondisi berjalan saat ini, proses pemanfaatan layanan digital pemerintahan di Kabupaten Jombang digambarkan sebagai berikut:
1. Warga yang membutuhkan layanan publik (misalnya permohonan akta kependudukan, pengecekan PBB, atau konsultasi perizinan) harus mencari dan membuka situs web masing-masing OPD secara terpisah melalui peramban.
2. Di setiap situs web OPD, pengguna diwajibkan melakukan registrasi manual akun lokal baru, mengisi ulang data identitas (NIK, Nama, Alamat), dan mengingat kombinasi kata sandi yang berlainan.
3. Meskipun portal web JOSS Fase 1 telah menyediakan SSO untuk beberapa situs web, akses pengguna yang menggunakan ponsel pintar sering terhambat oleh tata letak web yang belum responsif serta ketidakmampuan peramban mobile dalam mempertahankan sesi secara aman.
4. Pemberitahuan status pengajuan dokumen sebagian besar masih mengandalkan pesan SMS manual, pengecekan berkala secara mandiri ke situs web, atau kehadiran fisik ke loket kantor dinas.

### 8.2. Permasalahan yang Terjadi
Berdasarkan evaluasi terhadap kondisi eksisting, teridentifikasi sejumlah kendala kritikal (*pain points*):
* **Fragmentasi Akun (Account Silos):** Masyarakat mengeluhkan kejenuhan registrasi (*registration fatigue*) akibat banyaknya akun yang harus dibuat pada sistem OPD yang terpisah.
* **Risiko Keamanan Kredensial:** Pengguna cenderung menggunakan kata sandi yang lemah dan berulang di berbagai situs web OPD, meningkatkan kerentanan pencurian data identitas.
* **Tingginya Beban Verifikasi Manual:** Setiap OPD harus memverifikasi keabsahan KTP pemohon secara berulang-ulang karena belum tersedianya repositori KYC terpusat tingkat kabupaten.
* **Ketiadaan Saluran Responsif Real-Time:** Ketiadaan mekanisme *Push Notification* berbasis OS membuat masyarakat sering terlambat mengetahui bahwa berkas permohonannya membutuhkan perbaikan atau telah selesai diproses.
* **Kesenjangan Kapabilitas Pemeliharaan Internal:** Tim teknis internal Diskominfo di masa lalu mengalami kendala dalam memperluas ekosistem mobile karena keterbatasan dokumentasi arsitektur dan belum tuntasnya proses alih pengetahuan (*transfer of knowledge*).

---

## 9. PROSES BISNIS YANG DIUSULKAN (TO-BE)

### 9.1. Alur Layanan Setelah Digitalisasi
Dengan diterapkannya aplikasi JOSS Mobile Fase 2, transformasi proses bisnis diarahkan ke model pelayanan satu pintu terpadu:
1. **Satu Akun Terverifikasi untuk Seluruh Layanan:** Pengguna cukup melakukan satu kali pendaftaran di JOSS Mobile dengan alur 3 tahap terstandarisasi. Data diverifikasi secara terpadu melalui e-KYC (KTP & swafoto) yang langsung terhubung ke Keycloak SSO.
2. **Katalog Cerdas & Akses Langsung (Single Window):** Pengguna dapat mencari seluruh katalog layanan OPD dari beranda aplikasi JOSS Mobile. Saat layanan dipilih, aplikasi mengaktifkan gerbang *In-App WebView SSO Gateway* yang secara otomatis menyuntikkan token otentikasi aktif (`?token=<access_token>`), sehingga pengguna langsung masuk ke halaman layanan OPD tanpa perlu login ulang.
3. **Penyampaian Informasi & Notifikasi Proaktif:** Pembaruan status verifikasi akun, pengumuman daerah, dan tindak lanjut permohonan dikirimkan secara seketika melalui *Push Notification* langsung ke layar ponsel pintar pengguna.
4. **Keamanan Bertingkat & Enkripsi Kredensial:** Token autentikasi dan kunci sesi disimpan di dalam brankas perangkat terenkripsi (*EncryptedSharedPreferences / Keychain*), sementara kode rahasia aplikasi disamarkan (*obfuscated*) menggunakan library C/Dart biner untuk menangkal serangan dekompilasi.

### 9.2. Perubahan Signifikan dari Kondisi Eksisting

| Dimensi Analisis | Kondisi Eksisting (*As-Is*) | Kondisi Diusulkan (*To-Be*) |
|---|---|---|
| **Akses Saluran** | Tersebar di berbagai situs web peramban desktop yang belum ramah layar sentuh ponsel. | Terpusat dalam satu aplikasi *Cross-Platform Mobile App* (Flutter) untuk Android & iOS yang modern dan intuitif. |
| **Mekanisme Login** | Multi-login; pengguna membuat dan menghafal *username/password* berbeda di tiap OPD. | *Single Sign-On (SSO)* terpusat berbasis Keycloak OAuth 2.0; satu akun untuk seluruh layanan daerah. |
| **Pendaftaran & KYC** | Pengisian formulir manual berulang di tiap dinas; verifikasi KTP fisik di loket pelayanan. | Pendaftaran terpadu 3 langkah dengan validasi berjenjang master wilayah dan unggah dokumen digital e-KYC (KTP + selfie). |
| **Akses Aplikasi OPD** | Pengguna keluar dari portal dan login ulang secara manual di situs web OPD terkait. | *Seamless In-App WebView SSO Gateway*; sistem menyuntikkan token autentikasi aktif secara otomatis. |
| **Kanal Notifikasi** | Bergantung pada SMS manual atau pengguna harus mengecek situs web dinas secara berkala. | *Real-Time Push Notification* melalui Firebase Cloud Messaging (FCM) dan pusat notifikasi terfilter di aplikasi. |
| **Penyimpanan Kredensial** | Disimpan pada penyimpanan lokal peramban (*localStorage / cookies*) yang rentan skrip XSS. | Disimpan di dalam brankas perangkat terenkripsi tingkat perangkat keras (*flutter_secure_storage* / Keychain / KeyStore). |
| **Kemandirian SDM Daerah**| Ketergantungan tinggi pada konsultan eksternal pasca-serah-terima sistem. | Penguasaan penuh oleh programmer internal Diskominfo melalui program *Transfer of Knowledge (ToT)* dan uji kompetensi. |

---

## 10. DIAGRAM PROSES BISNIS & BLUEPRINT ALUR

Dokumen ini memetakan seluruh interaksi fungsional antara pengguna, antarmuka mobile JOSS, gateway API, microservice daerah, serta server Keycloak SSO melalui standar visual diagram terstruktur.

### 10.1. Use Case Diagram

```mermaid
flowchart LR
    subgraph Aktor
        U["Warga / Pengguna Publik"]
        NA["Tenaga Kerja Non-ASN"]
        A["Pegawai / ASN Staff"]
        KB["Kepala Bidang / Atasan ASN"]
        ADM["Admin / Verifikator Diskominfo"]
    end

    subgraph Sistem ["Sistem JOSS Mobile Fase 2"]
        UC01["UC-01: Registrasi Akun Warga 3 Langkah"]
        UC02["UC-02: Unggah Dokumen KYC (KTP dan Selfie)"]
        UC03["UC-03: Login Terpusat SSO Keycloak & Reset Sandi"]
        UC04["UC-04: Kelola Sesi dan Refresh Token"]
        UC05["UC-05: Lihat Status Profil dan Verifikasi KYC"]
        UC06["UC-06: Cari dan Telusuri Katalog Layanan OPD"]
        UC07["UC-07: Akses Layanan Web via SSO In-App WebView"]
        UC08["UC-08: Terima dan Kelola Push Notifikasi"]
        UC09["UC-09: Akses Portal Bantuan dan Pengaduan Helpdesk"]
        UC10["UC-10: Verifikasi dan Validasi Berkas KYC Warga"]
        UC11["UC-11: E-Office ASN (Presensi Read-Only, Aktivitas, TPP HTML)"]
        UC12["UC-12: Verifikasi Aktivitas Bawahan (Khusus Kepala Bidang)"]
        UC13["UC-13: Berita Kabar Jombang & Direktori POI + Google Maps"]
        UC14["UC-14: Button Telepon Darurat Call 112"]
        UC15["UC-15: Presensi Non-ASN (GPS Geofencing, Swafoto & Riwayat)"]
    end

    U --> UC01
    U --> UC02
    U --> UC03
    U --> UC05
    U --> UC06
    U --> UC07
    U --> UC08
    U --> UC09
    U --> UC13
    U --> UC14

    NA --> UC03
    NA --> UC04
    NA --> UC06
    NA --> UC08
    NA --> UC13
    NA --> UC14
    NA --> UC15

    A --> UC03
    A --> UC04
    A --> UC05
    A --> UC06
    A --> UC07
    A --> UC08
    A --> UC11
    A --> UC13
    A --> UC14

    KB --> UC11
    KB --> UC12

    ADM --> UC10
```

#### Tabel Pemetaan Use Case Fungsional

| Kode Use Case | Nama Use Case | Aktor Terlibat | Deskripsi Interaksi Fungsional |
|---|---|---|---|
| `UC-01` | Registrasi Akun Warga 3 Langkah `🆕 [UPDATE v1.1]` | Calon Pengguna (Warga) | Calon pengguna memasukkan NIK, nama, jenis kelamin, email, no. WhatsApp, kata sandi, dan memilih wilayah domisili secara berjenjang. |
| `UC-02` | Unggah Dokumen KYC | Calon Pengguna (Warga) | Pengguna mengambil foto KTP fisik dan swafoto memegang KTP melalui kamera/galeri dan mengunggahnya ke server pendaftaran. |
| `UC-03` | Login Terpusat SSO Keycloak & Reset Sandi | Warga & ASN | Pengguna login via ROPC grant atau mengajukan permohonan reset kata sandi melalui tautan email resmi Keycloak. |
| `UC-04` | Kelola Sesi & Refresh Token | Sistem (Internal) & Pengguna | Aplikasi secara proaktif memperbarui *access token* yang hampir kedaluwarsa menggunakan *refresh token* tanpa memutus alur pengguna. |
| `UC-05` | Lihat Status Profil & Akun KYC | Warga & ASN | Pengguna memeriksa lencana status verifikasi (Belum Terverifikasi, Menunggu, Terverifikasi, Ditolak) pada kartu profil dan banner beranda. |
| `UC-06` | Cari & Telusuri Katalog Layanan | Warga & ASN | Pengguna mencari layanan publik berdasarkan kata kunci, kategori dinas, atau memilih dari grid layanan populer di Jombang. |
| `UC-07` | Akses Layanan via SSO In-App WebView | Warga & ASN | Pengguna membuka layanan web dinas langsung di dalam aplikasi; sistem menyuntikkan token aktif sehingga layanan terbuka dalam status terotentikasi. |
| `UC-08` | Terima & Kelola Notifikasi | Warga & ASN | Pengguna menerima pemberitahuan instan FCM pada status bar, melihat daftar notifikasi terkelompok tanggal, dan mengakses aksi berkas (`Bukti Pengambilan`, `Unduh PDF`, `Lihat Berkas`). |
| `UC-09` | Akses Portal Bantuan Helpdesk | Warga & ASN | Pengguna mengakses pusat bantuan, FAQ, dan kanal Helpdesk Pemkab Jombang secara langsung dari menu pengaturan/sidebar. |
| `UC-10` | Verifikasi Berkas KYC Warga | Admin / Verifikator Diskominfo | Petugas Diskominfo memeriksa kecocokan data NIK, foto KTP, dan swafoto pemohon pada dashboard admin web lalu memberikan status pengesahan. |
| `UC-11` | E-Office ASN (Presensi, Aktivitas, TPP) `🆕 [UPDATE v1.1]` | Pegawai Staff & Kepala Bidang | Pegawai mengakses rekap/histori Presensi (*read-only*), input/ubah/hapus Aktivitas harian, dan melihat rincian TPP (render respons HTML dinamis dari API). |
| `UC-12` | Verifikasi Aktivitas Bawahan `🆕 [UPDATE v1.1]` | Kepala Bidang / Atasan ASN | Kepala Bidang meninjau daftar bawahan, capaian poin bulanan, serta menyetujui/menolak aktivitas bawahan (satuan atau *bulk*); tombol ini *disabled* bagi Staff. |
| `UC-13` | Berita Daerah & Direktori POI `🆕 [UPDATE v1.1]` | Warga & ASN | Pengguna membaca berita resmi *Kabar Jombang* (pencarian & filter jenis/tanggal) serta menjelajahi peta lokasi POI dan membuka rute navigasi langsung di Google Maps. |
| `UC-14` | Button Telepon Darurat Call 112 `🆕 [UPDATE v1.1]` | Warga & ASN | Pengguna menekan tombol *Call 112* pada navigasi bawah, mengonfirmasi pop-up dialog, dan dialihkan ke Phone Dialer OS dengan nomor `112` terisi otomatis. |
| `UC-15` | Presensi Non-ASN (Geofencing & Swafoto) `🆕 [UPDATE v1.1]` | Tenaga Kerja Non-ASN | Tenaga Kerja Non-ASN melakukan presensi masuk/pulang berbasis peta GPS, validasi geofencing radius, proteksi Anti-Fake GPS, swafoto verifikasi, dan melihat rekap riwayat presensi. |

---

### 10.2. Alur Proses Pendaftaran Warga & Unggah Dokumen KYC `🆕 [UPDATE v1.1 - Penyelarasan 3 Langkah]`

Diagram aktivitas ini menggambarkan tata cara calon pengguna melakukan pendaftaran akun baru secara berurutan melewati **3 tahapan formulir dinamis** hingga data tersimpan di `micro-joss-daftar`.

```mermaid
sequenceDiagram
    autonumber
    actor W as Warga (Pemohon)
    participant M as Aplikasi JOSS Mobile
    participant Wl as Microservice Wilayah
    participant Reg as Microservice Pendaftaran
    participant KC as Keycloak SSO Server

    W->>M: Tap "Daftar disini" dari Halaman Login
    Note over W,M: Langkah 1/3: Data Diri, Kontak & Akun (NIK 16 digit, Nama, Kelamin, Email, No WA +62/08, Kata Sandi)
    W->>M: Masukkan Data Diri, Kontak & Kata Sandi lalu Klik Selanjutnya
    M->>M: Validasi NIK 16 digit, Format Email, No WA & Aturan Kata Sandi
    
    Note over W,M: Langkah 2/3: Alamat & Wilayah Domisili Berjenjang
    M->>Wl: GET master/provinsi
    Wl-->>M: Daftar Provinsi
    W->>M: Pilih Provinsi
    M->>Wl: GET master/kabupaten?prov_id=...
    Wl-->>M: Daftar Kabupaten
    W->>M: Pilih Kabupaten
    M->>Wl: GET master/kecamatan?kab_id=...
    Wl-->>M: Daftar Kecamatan
    W->>M: Pilih Kecamatan
    M->>Wl: GET master/kelurahan?kec_id=...
    Wl-->>M: Daftar Kelurahan
    W->>M: Masukkan RT, RW, Kode Pos, & Alamat Detail lalu Klik Selanjutnya
    
    Note over W,M: Langkah 3/3: Lampirkan Identitas e-KYC & Persetujuan
    W->>M: Ambil/Unggah Foto Fisik KTP & Swafoto dengan KTP
    W->>M: Centang Persetujuan Syarat & Ketentuan serta Kebijakan Privasi
    W->>M: Klik "Kirim Data Sekarang"
    
    M->>Reg: POST /registrasi/submit (Multipart Form: Data + KTP + Selfie)
    alt Berhasil Disimpan
        Reg->>KC: Inisialisasi User Akun (Role: WARGA, Status: PENDING_KYC)
        Reg-->>M: Respons 200 OK (Pendaftaran Berhasil)
        M-->>W: Tampilkan Layar "Selamat, Akunmu Sedang Diverifikasi"
    else Terjadi Duplikasi NIK / Format Tidak Valid
        Reg-->>M: Respons 400/409 (NIK Sudah Terdaftar / Data Tidak Valid)
        M-->>W: Tampilkan Pesan Galat yang Spesifik
    end
```

#### Rincian Langkah Operasional Registrasi

| Fase Operasional | Aksi Pengguna & Validasi Sistem | Parameter Kunci / Endpoint Terkait | Status Akhir |
|---|---|---|---|
| **Langkah 1/3: Data Diri, Kontak & Kata Sandi** | Pengguna menginput NIK (16 digit numerik), Nama Lengkap sesuai KTP, Jenis Kelamin, Email, Nomor WhatsApp (`+62` / `08`), Kata Sandi (`8-12` karakter, huruf besar, kecil, angka, karakter khusus `#?!&@`), dan Konfirmasi Kata Sandi. | Client-side Regex NIK `^[0-9]{16}$`, Email, Phone Normalizer & Password Validator | Data tersimpan di memory state `RegistrationBloc`. |
| **Langkah 2/3: Alamat Domisili Berjenjang** | Sistem meminta daftar wilayah ke server secara dinamis: Provinsi $\rightarrow$ Kabupaten $\rightarrow$ Kecamatan $\rightarrow$ Kelurahan. Pengguna melengkapi nomor RT, RW, Kode Pos (5 digit), dan Alamat Detail. | `GET /master/provinsi`<br>`GET /master/kabupaten`<br>`GET /master/kecamatan`<br>`GET /master/kelurahan` | Objek wilayah terpilih dikaitkan ke data pendaftaran. |
| **Langkah 3/3: Dokumen e-KYC & Persetujuan** | Pengguna mengunggah Foto KTP dan Swafoto dengan KTP (preview nama & ukuran file + opsi *Ganti file*), lalu mencentang persetujuan Syarat & Ketentuan serta Kebijakan Privasi sebelum tombol **`Kirim Data Sekarang`** aktif. | File image capture/picker (MIME: `.jpg`, `.jpeg`, `.png`, max 5MB) | Form multipart siap dikirim. |
| **Pengiriman & Eksekusi** | Aplikasi mengirim data lengkap beserta berkas fisik via *multipart/form-data* ke microservice pendaftaran, lalu menampilkan konfirmasi *"Selamat, Akunmu Sedang Diverifikasi"*. | `POST /registrasi/submit` (Header: `User-Agent: yaak`) | Akun terbentuk di Keycloak; berkas KYC masuk antrean verifikasi. |

---

### 10.3. Alur Proses Autentikasi Terpusat SSO Keycloak & Refresh Token

Blueprint berikut mengilustrasikan alur login pengguna menggunakan protokol OAuth 2.0 Resource Owner Password Credentials (ROPC) grant, penyimpanan token aman, serta siklus hidup peremajaan token (*token refresh cycle*).

```mermaid
sequenceDiagram
    autonumber
    actor U as Pengguna (Warga / ASN)
    participant APP as Antarmuka JOSS Mobile
    participant SEC as Flutter Secure Storage
    participant KC as Server SSO Keycloak (jombangkab)
    participant PROF as Microservice Profil JOSS

    U->>APP: Masukkan NIK/Username dan Kata Sandi
    APP->>KC: POST /realms/jombangkab/protocol/openid-connect/token<br>(grant_type=password, client_id, client_secret, credentials)
    alt Kredensial Valid
        KC-->>APP: Return Tokens (access_token, refresh_token, expires_in)
        APP->>SEC: Enkripsi & Simpan auth_tokens (KeyStore / Keychain)
        APP->>PROF: GET /profile (Header: Bearer <access_token>)
        PROF-->>APP: Profil Pengguna (Nama, NIK, Status KYC, Role)
        APP-->>U: Arahkan ke Halaman Beranda (Status Terautentikasi)
    else Kredensial Tidak Cocok
        KC-->>APP: Return 401 Unauthorized / Invalid Grant
        APP-->>U: Tampilkan Pesan "NIK atau Kata Sandi Salah"
    end

    Note over APP,KC: Siklus Otomatis: Saat access_token Mendekati Kedaluwarsa
    APP->>SEC: Baca refresh_token Terenkripsi
    APP->>KC: POST /realms/jombangkab/protocol/openid-connect/token<br>(grant_type=refresh_token, client_id, client_secret, refresh_token)
    alt Refresh Sukses
        KC-->>APP: Return Token Baru (access_token_baru, refresh_token_baru)
        APP->>SEC: Perbarui Penyimpanan auth_tokens Terenkripsi
    else Refresh Token Kedaluwarsa / Dicabut
        KC-->>APP: Return 400 Bad Request (Token Expired)
        APP->>SEC: Hapus Seluruh Sesi Lokal (Clean Cache)
        APP-->>U: Arahkan ke Layar Login dengan Notifikasi Sesi Berakhir
    end
```

#### Rincian Langkah Siklus Autentikasi

| Tahapan Siklus | Entitas Terlibat | Mekanisme & Parameter Keamanan | Hasil / Output |
|---|---|---|---|
| **Pengiriman Kredensial** | `AuthBloc` $\rightarrow$ Keycloak Token Endpoint | `POST /realms/jombangkab/protocol/openid-connect/token`<br>Payload: `grant_type=password`, `client_id=joss-mobile`, `client_secret` (terenkripsi via *envied*), `username`, `password`, `scope=openid offline_access` | Keycloak menerbitkan pasangan JWT token resmi. |
| **Penyimpanan Kredensial** | Data Layer $\rightarrow$ `FlutterSecureStorage` | Kunci sesi disimpan di Android Keystore / iOS Keychain; tidak dapat dibaca oleh aplikasi lain maupun saat backup biasa. | Token aman tersimpan secara persisten. |
| **Pengambilan Profil** | App $\rightarrow$ `micro-joss-profile` | `GET /profile` dengan otorisasi Bearer token. | Data identitas, nama lengkap, dan status lencana ditampilkan di beranda. |
| **Penyegaran Sesi Berkala** | Interceptor Dio / Timer Background | `grant_type=refresh_token`. Dilakukan sebelum token kedaluwarsa tanpa menginterupsi interaksi pengguna. | Masa aktif sesi diperpanjang secara transparan. |
| **Pencabutan Sesi (Logout)** | App $\rightarrow$ Keycloak Logout Endpoint | `POST /realms/jombangkab/protocol/openid-connect/logout`<br>Kredensial lokal di brankas perangkat dihapus bersih. | Sesi di server dicabut; status kembali ke *Unauthenticated*. |

---

### 10.4. Alur Proses Akses Katalog Layanan & In-App Webview SSO Bypass Gateway

Diagram alur berikut menjelaskan bagaimana pengguna menjelajahi direktori layanan publik Kabupaten Jombang, bagaimana sistem mencatat statistik akses warga (*analytics counter*), serta bagaimana mekanisme penyuntikan token (*SSO Bypass*) bekerja saat membuka layanan web OPD di dalam aplikasi.

```mermaid
flowchart TD
    Start([Pengguna Membuka Menu Layanan]) --> FetchCatalog["Aplikasi Mengambil Katalog:<br>GET /micro-joss-menu/menu?platform=mobile"]
    FetchCatalog --> RenderGrid["Render Grid Layanan & Kategori Bidang"]
    RenderGrid --> UserClick["Pengguna Menekan Salah Satu Kartu Layanan (Contoh: Dukcapil / PBB)"]
    
    UserClick --> CheckBypass{"Apakah Layanan Mendukung<br>authBypassMobile == true?"}
    
    CheckBypass -->|Layanan Publik Standar| OpenNormal["Buka URL Layanan Secara Standar<br>di Webview atau Browser Eksternal"]
    
    CheckBypass -->|Layanan Terintegrasi SSO| CheckSession{"Apakah Pengguna Sudah<br>Login di JOSS Mobile?"}
    
    CheckSession -->|Belum Login| PromptLogin["Tampilkan Dialog Peringatan:<br>Layanan Memerlukan Login Akun JOSS"]
    PromptLogin --> RedirectAuth["Arahkan Pengguna ke Halaman Login"]
    
    CheckSession -->|Sudah Login| GetToken["Ambil access_token Aktif<br>dari Secure Storage"]
    GetToken --> InjectToken["Konstruksi URL SSO Bypass:<br>URL_LAYANAN + /mobile?token= + access_token"]
    
    InjectToken --> RecordMetric["Kirim Pencatatan Statistik Penggunaan:<br>POST /micro-joss-menu/counter"]
    
    RecordMetric --> LaunchWebView["Buka flutter_inappwebview:<br>Muat Halaman Web OPD dengan Token Terinjeksi"]
    
    LaunchWebView --> OPDValidation{"Server OPD Memvalidasi Token<br>ke Server Keycloak SSO"}
    OPDValidation -->|Token Valid| DisplayAuthed["Pengguna Langsung Masuk ke Layanan OPD<br>dalam Status Sudah Login"]
    OPDValidation -->|Token Kedaluwarsa| RefreshAndRetry["Perbarui Token dan Coba Ulang Akses"]
```

#### Rincian Langkah Akses Layanan & SSO Bypass

| No | Langkah Alur | Komponen Pelaksana | Deskripsi Rinci |
|---|---|---|---|
| 1 | Pengambilan Direktori | `ServicesBloc` | Mengonsumsi `GET /menu?platform=mobile` dan `GET /menu/kategori` dari *micro-joss-menu*. Menampilkan daftar layanan lengkap beserta ikon resminya. |
| 2 | Deteksi Fitur Bypass | `ServiceEntity` Model | Memeriksa nilai properti `authBypassMobile`. Jika bernilai `true`, layanan membutuhkan identitas pengguna aktif untuk login otomatis. |
| 3 | Validasi Status Pengguna | `AuthBloc` State | Memastikan pengguna telah berstatus `Authenticated`. Jika anonim, aplikasi meminta pengguna login atau registrasi terlebih dahulu. |
| 4 | Injeksi Token Otorisasi | In-App Webview Launcher | Menyusun URL tujuan akhir dengan menyisipkan parameter token resmi: `<service_url>/mobile?token=<access_token>`. |
| 5 | Pencatatan Analitik | Analytics Service | Memanggil endpoint `POST /counter` dengan payload `{"platform": "mobile", "code": "<service_code>"}` guna mencatat metrik frekuensi akses layanan oleh masyarakat. |
| 6 | Penayangan Halaman | `flutter_inappwebview` | Membuka antarmuka aplikasi OPD di dalam jendela peramban aman internal aplikasi yang terisolasi dengan kontrol navigasi kembali (*back button*). |

---

### 10.5. Alur Proses Notifikasi Terpadu (FCM Push & Pusat Notifikasi) `🆕 [UPDATE v1.1]`

```mermaid
sequenceDiagram
    autonumber
    participant S as Server Backend Pemkab / OPD
    participant FCM as Firebase Cloud Messaging (FCM)
    participant DEV as Perangkat Mobile Pengguna
    participant NL as NotificationListBloc & Database Lokal

    DEV->>FCM: Registrasi Perangkat & Dapatkan FCM Token Perangkat
    DEV->>S: Simpan/Sinkronisasi FCM Token (Broadcast Topic & Personal User ID)
    
    Note over S,DEV: Terjadi Peristiwa (Broadcast Pengumuman / Personal: e-KTP, Presensi, Talenta, JDIH)
    S->>FCM: Kirim Pesan Push (Payload: Title, Body, Source, ActionButtons, DeepLink)
    FCM->>DEV: Push Notification ke Ponsel Pengguna
    
    alt Aplikasi Berjalan di Depan Layar (Foreground)
        DEV->>DEV: Tangkap Event onMessage
        DEV->>DEV: Panggil flutter_local_notifications (Channel: high_importance)
        DEV-->>DEV: Munculkan Heads-Up Banner Notifikasi & Dot Hijau pada Lonceng Beranda
    else Aplikasi di Latar Belakang / Mati (Background / Terminated)
        DEV-->>DEV: Ditangani oleh System Tray Notifikasi Android/iOS
    end
    
    DEV->>NL: Kelompokkan Notifikasi per Tanggal (HARI INI / KEMARIN)
    NL-->>DEV: Tampilkan Kartu Aksi (Bukti Pengambilan / Unduh PDF / Lihat Berkas)
```

* **Pemutusan Token saat Logout:** Saat pengguna logout dari aplikasi, aplikasi wajib melakukan *unlink* `device_fcm_token` dari User ID/NIP tersebut di backend agar notifikasi personal tidak terkirim ke akun lain pada perangkat yang sama.

---

### 10.6. Alur Verifikasi & Pengesahan Status KYC Warga

```mermaid
flowchart LR
    A["Warga Mengunggah KTP dan Selfie<br>Status: Menunggu Verifikasi"] --> B["Antrean Data pada Backoffice<br>Admin Diskominfo Jombang"]
    B --> C{"Verifikator Memeriksa:<br>1. Kejelasan Foto KTP<br>2. Kesesuaian NIK dan Wajah<br>3. Keaslian Swafoto"}
    C -->|Sesuai dan Valid| D["Setujui Verifikasi (Approved)"]
    C -->|Foto Buram atau Tidak Cocok| E["Tolak Verifikasi (Rejected) dengan Catatan Alasan"]
    
    D --> F["Update Atribut Keycloak User:<br>kyc_status = VERIFIED<br>Role Ditambahkan: WARGA_VERIFIED"]
    E --> G["Update Atribut Keycloak User:<br>kyc_status = REJECTED<br>Catatan Penolakan Disimpan"]
    
    F --> H["Kirim Push Notification:<br>Selamat! Akun JOSS Anda Telah Terverifikasi"]
    E --> I["Kirim Push Notification:<br>Verifikasi Akun Gagal: Silakan Unggah Ulang Dokumen"]
```

---

### 10.7. Alur Proses Modul E-Office ASN (Khusus Pegawai) `🆕 [UPDATE v1.1]`

Modul **E-Office** bersifat **eksklusif bagi Pegawai/ASN Pemerintah Kabupaten Jombang** (`ROLE_ASN`) dan tertutup bagi akun masyarakat umum. Di dalam modul E-Office, hak akses dibedakan berdasarkan peran struktural menjadi **Kepala Bidang / Atasan** dan **Staff / Non-Atasan**.

```mermaid
flowchart TD
    Start([Pengguna Tap Menu E-Office]) --> CheckASN{"Apakah Pengguna<br>Berperan Pegawai / ASN?"}
    CheckASN -->|Bukan ASN / Warga Umum| Deny["Akses Ditolak / Menu Tersembunyi:<br>Khusus Pegawai Pemkab Jombang"]
    CheckASN -->|Pegawai / ASN| Dash["Dashboard E-Office:<br>Foto, NIP, Nama, OPD, Jabatan & Presensi Hari Ini"]
    
    Dash --> M1["1. Presensi (Read-Only)<br>Rekap & Histori Bulanan"]
    Dash --> M2["2. Aktivitas Pegawai<br>List, Detail RHK, Tambah/Ubah/Hapus"]
    Dash --> M3{"3. Verifikasi Aktivitas<br>Apakah Role Kepala Bidang?"}
    Dash --> M4["4. TPP Pegawai<br>Hit API TPP & Render Respons HTML Dinamis"]

    M3 -->|Ya: Kepala Bidang| Verif["Aktif: Daftar Bawahan, Poin Capaian,<br>Verifikasi Satuan & Bulk (Setujui/Tolak + Catatan)"]
    M3 -->|Tidak: Staff| Disabled["Tombol Disabled + Proteksi API 403 Forbidden"]
```

#### Rincian Sub-Modul E-Office ASN

| Sub-Modul | Target Pengguna | Mekanisme & Fitur Operasional |
|---|---|---|
| **1. Presensi (*Read-Only*)** | Seluruh ASN (Staff & Kabid) | Menampilkan metrik periode bulan (`Jumlah Hari`, `Hari Efektif`, `Jumlah Presensi`), status `HARI INI`, serta daftar histori `Presensi Masuk` & `Presensi Pulang` lengkap dengan jadwal dan badge status (`Tepat Waktu`, `Terlalu Cepat`, `Belum Presensi`). Modul ini **hanya menampilkan histori** (tanpa input absen/kamera). |
| **2. Aktivitas Pegawai** | Seluruh ASN (Staff & Kabid) | Menampilkan ringkasan metrik (`Total Aktivitas`, `Disetujui`, `Pending`), kartu rekap per tanggal, `Detail Aktivitas` (`RHK`, `Beban Kerja`, `Jenis Aktivitas`, `Durasi`, `Poin`), form `Tambah Aktivitas` (dengan pembatasan rentang tanggal pengisian aktif, pilihan RHK & aktivitas, durasi, deskripsi), serta aksi `Ubah`/`Hapus` untuk aktivitas berstatus `Menunggu verifikasi` dan kotak `Catatan Verifikator` untuk yang sudah diverifikasi. |
| **3. Verifikasi Aktivitas** | **Khusus Kepala Bidang / Atasan** *(Disabled bagi Staff)* | Menampilkan pemilih `Periode Bulan`, daftar bawahan lengkap dengan metrik `SETUJU`/`TOLAK`/`PENDING` & progress bar capaian poin bulanan. Kepala Bidang dapat membuka detail rekap bawahan lalu memverifikasi secara **satuan** atau **massal (`Pilih semua` $\rightarrow$ `Verifikasi X Aktivitas`)** dengan hasil `Setujui` atau `Tolak` beserta `Catatan Verifikator`. |
| **4. TPP (Tambahan Penghasilan Pegawai)** | Seluruh ASN (Staff & Kabid) | Aplikasi memanggil endpoint API TPP Pemkab Jombang menggunakan Bearer Token SSO Keycloak. Server mengembalikan **respons berformat HTML dinamis** yang langsung di-render oleh aplikasi mobile sehingga struktur tabel, komponen potongan, dan tampilan rincian TPP dapat diperbarui kapan saja dari sisi server tanpa perlu update aplikasi. |

---

### 10.8. Alur Proses Modul Berita Daerah ("Kabar Jombang") `🆕 [UPDATE v1.1]`

```mermaid
flowchart LR
    Home["Beranda: Kabar Jombang Hari Ini<br>(Carousel Kartu + Lihat Semua)"] -->|Tap Kartu| Detail["Halaman Detail Berita<br>(Hero Image, Kategori, Tanggal,<br>Penulis, Ringkasan & Isi Lengkap)"]
    Home -->|Tap Lihat Semua| List["Halaman Daftar Kabar Jombang<br>(Sumber: jombangkab.go.id/berita)"]
    List --> Search["Pencarian Kata Kunci & Filter:<br>Jenis Berita + Rentang Tanggal (Mulai - Akhir)"]
    Search --> List
    List -->|Tap Artikel| Detail
```

---

### 10.9. Alur Proses Modul Direktori Point-of-Interest (POI) & Google Maps `🆕 [UPDATE v1.1]`

```mermaid
flowchart TD
    Home["Beranda: Jelajahi Tempat Iconic<br>(Preview Peta + Tekan disini untuk mencari)"] --> Map["Layar Peta Interaktif POI Full-Screen<br>(Marker POI, Lokasi GPS User, Re-Center)"]
    Map --> Filter["Filter Chip Kategori & Search Bar POI"]
    Filter --> Map
    Map -->|Tap Marker POI| Sheet["Bottom Sheet Detail POI:<br>Nama, Kategori, Alamat, Deskripsi, Galeri Foto, Share"]
    Sheet -->|Tap 'Rute ke Sana'| GMaps["Buka Aplikasi Google Maps (Intent Koordinat Lat/Lng)<br>atau Fallback Browser Google Maps"]
```

---

### 10.10. Alur Proses Modul BUTTON TELEPON (Call Center 112) `🆕 [UPDATE v1.1]`

```mermaid
flowchart LR
    Nav["Bottom Navigation Bar:<br>Tap Menu 'Call 112'"] --> Popup{"Pop-up Konfirmasi<br>Hubungi Call Center 112?"}
    Popup -->|Tap 'Batal'| Stay["Pop-up Tertutup<br>Tetap di Halaman Sebelumnya"]
    Popup -->|Tap 'Ya'| Dialer["Panggil Intent tel:112 (url_launcher)<br>Buka Phone Dialer OS dengan Angka 112 Terisi"]
```

---

### 10.11. Alur Proses Lupa & Reset Kata Sandi via Tautan Email Keycloak `🆕 [UPDATE v1.1]`

Sesuai arsitektur standar Keycloak SSO (`sso-v2.jombangkab.go.id`), mekanisme pemulihan kata sandi menggunakan **tautan resmi email (*reset password link*)**, bukan OTP in-app:

```mermaid
sequenceDiagram
    autonumber
    actor U as Pengguna (Warga / ASN)
    participant APP as JOSS Mobile
    participant KC as Keycloak SSO Server
    participant MAIL as Inbox Email Pengguna

    U->>APP: Tap "Lupa kata sandi?" di Halaman Login
    APP->>KC: Kirim Permohonan Reset (Input Email / Flow Recovery Keycloak)
    KC-->>MAIL: Kirim Email Resmi Berisi Tautan Reset Password (Single-Use & Expiring)
    APP-->>U: Tampilkan Halaman Konfirmasi "Periksa email Anda"
    U->>MAIL: Buka Email & Klik Tautan Reset Password
    MAIL->>KC: Akses Halaman Pembaruan Sandi Resmi Keycloak
    U->>KC: Masukkan Kata Sandi Baru & Konfirmasi Sesuai Password Policy
    KC-->>U: Konfirmasi Berhasil Diperbarui
    U->>APP: Kembali ke JOSS Mobile & Login dengan Kata Sandi Baru
```

---

### 10.12. Alur Proses Modul Presensi Non-ASN (Geofencing GPS & Swafoto) `🆕 [UPDATE v1.1]`

Berbeda dengan modul Presensi di dalam E-Office ASN yang bersifat *read-only* (hanya histori), modul **Presensi Non-ASN** di bawah kategori **Kepegawaian** menyediakan alur *clock-in* dan *clock-out* secara *native* untuk Tenaga Kerja Non-ASN.

```mermaid
flowchart TD
    Start([Tap Menu Presensi Non ASN]) --> CheckRole{"Apakah Akun<br>Tenaga Kerja Non-ASN?"}
    CheckRole -->|Bukan Non-ASN / Warga| Deny["Akses Ditolak:<br>Khusus Tenaga Kerja Non-ASN"]
    CheckRole -->|Non-ASN| MapView["Tampilkan Peta GPS, Status GPS,<br>Jam Real-Time WIB & Tab Masuk/Pulang"]
    MapView --> Security{"Cek GPS Aktif, Radius Geofencing,<br>Anti-Fake GPS & Anti-Root"}
    Security -->|Gagal / Mock / Luar Radius| Block["Blokir Presensi & Tampilkan<br>Peringatan Lokasi/Keamanan"]
    Security -->|Valid| Cam["Tap KIRIM PRESENSI MASUK / PULANG<br>Buka Kamera Depan: Verifikasi Presensi"]
    Cam --> Preview["Layar Pratinjau Verifikasi Presensi<br>(Ulangi atau Simpan & Kirim Sekarang)"]
    Preview -->|Ulangi| Cam
    Preview -->|Simpan & Kirim Sekarang| Submit["POST Clock-In / Clock-Out<br>(Lat, Lng, Timestamp, Swafoto)"]
    Submit --> Update["Kartu Hari Ini & Sheet Rekap Presensi<br>(Tepat Waktu / Terlambat / Terlalu Cepat)"]
```

---

## 11. TUJUAN PENGEMBANGAN APLIKASI

### 11.1. Tujuan Strategis
1. **Perwujudan Ekosistem Satu Pintu (Single Window) SPBE:** Mengintegrasikan seluruh portal layanan sektoral pemerintah daerah ke dalam satu genggaman masyarakat yang terstandardisasi.
2. **Kedaulatan Identitas Digital Masyarakat Jombang:** Membangun basis identitas tunggal (*Single Digital Identity*) yang valid dan aman bagi seluruh penduduk Kabupaten Jombang untuk keperluan transaksi pelayanan publik elektronik.
3. **Peningkatan Indeks Kematangan SPBE Daerah:** Memenuhi indikator evaluasi Kementerian PANRB terkait keterpaduan layanan publik berbasis mobile dan penerapan SSO terintegrasi.
4. **Peningkatan Kepercayaan Publik (Public Trust):** Menyediakan sarana komunikasi dan interaksi resmi antara pemerintah daerah dengan warga secara modern, transparan, dan akuntabel.

### 11.2. Tujuan Operasional
1. **Mengeliminasi Duplikasi Akun:** Menggantikan proses registrasi mandiri di tiap situs web dinas dengan satu akun SSO Keycloak terverifikasi.
2. **Penyediaan Akses Layanan Cepat (Quick Access):** Menyediakan katalog interaktif dan pencarian cerdas yang mengarahkan warga ke layanan yang tepat dalam waktu kurang dari 5 detik.
3. **Efisiensi Waktu Pelayanan Publik:** Menghilangkan keharusan warga datang secara fisik ke kantor dinas hanya untuk verifikasi berkas awal atau sekadar mengetahui informasi status permohonan.
4. **Kemandirian Pengelolaan Teknis Diskominfo:** Memastikan tim programmer internal Diskominfo Jombang memiliki kecakapan penuh dalam memelihara, menguji, dan memperluas fitur aplikasi JOSS Mobile tanpa ketergantungan pada pihak ketiga.

---

## 12. MANFAAT PENGEMBANGAN

### 12.1. Manfaat Bagi Masyarakat
1. **Praktis dan Hemat Waktu:** Cukup mengingat satu akun dan satu aplikasi untuk mengurus seluruh keperluan administrasi kependudukan, perizinan, kesehatan, dan perpajakan di Kabupaten Jombang.
2. **Kemudahan Akses Kapan Saja:** Layanan publik dapat diakses 24 jam sehari, 7 hari seminggu langsung dari perangkat smartphone pribadi.
3. **Kepastian Informasi & Proaktif:** Mendapatkan kabar pembaruan status pengurusan layanan seketika melalui notifikasi perangkat tanpa rasa cemas kehilangan berkas.
4. **Keamanan Data Pribadi Terjamin:** Data identitas (NIK dan dokumen kependudukan) dilindungi dengan standar enkripsi modern sesuai amanat UU PDP.

### 12.2. Manfaat Bagi ASN dan Perangkat Daerah (OPD)
1. **Kanal Distribusi Layanan Siap Pakai:** OPD tidak perlu mengalokasikan anggaran terpisah untuk membangun aplikasi mobile masing-masing; cukup mendaftarkan URL dan API layanan mereka ke dalam JOSS Mobile.
2. **Beban Verifikasi Berkurang:** Pengguna yang mengakses layanan OPD telah melewati verifikasi identitas (e-KYC) di level portal induk JOSS, meminimalkan akun fiktif (*spammer*).
3. **Akses Cepat Bagi ASN:** Pegawai Pemkab Jombang dapat membuka sistem internal kedinasan (seperti portal kepegawaian Simpeg) secara langsung dari perangkat genggam dengan otentikasi NIP otomatis.

### 12.3. Manfaat Bagi Pimpinan Daerah & Tata Kelola SPBE
1. **Visibilitas dan Analitik Nyata (Data-Driven Policy):** Pimpinan daerah memperoleh data statistik pemanfaatan layanan publik secara riil melalui metrik klik dan jumlah pengguna aktif.
2. **Saluran Komunikasi Resmi Langsung:** Sarana sosialisasi kebijakan kepala daerah dan penyiaran informasi darurat (bencana alam, peringatan kesehatan) yang menjangkau puluhan ribu warga secara langsung.
3. **Efisiensi Anggaran TI Daerah:** Menghindari pemborosan belanja modal perangkat lunak (*software duplication*) di lingkungan dinas-dinas otonom.

---

## 13. IDENTIFIKASI & DAFTAR KEBUTUHAN SISTEM

Bab ini merinci hasil pemetaan kebutuhan sistem dan pembagian tanggung jawab teknis secara tegas antara **Pekerjaan Utama Tim Pengembang MBO (Konsultan)** dan **Tugas Rumah (PR) Tim Programmer Diskominfo Kabupaten Jombang**:
1. **Pekerjaan Utama Tim Pengembang MBO:** Merealisasikan seluruh arsitektur, modul aplikasi, keamanan, dan integrasi API yang dirumuskan pada dokumen analisis kesenjangan mobile ([FITUR_DAN_API.md](file:///d:/sso_jos/FITUR_DAN_API.md)).
2. **Tugas Rumah (PR) Tim Programmer Diskominfo Jombang:** Menyiapkan ketersediaan API backend, sinkronisasi database OPD, dan prasyarat akun yang menjadi dependensi dari hasil isian resmi kuesioner pra-kickoff.

---

### 13.1. Pemetaan Pekerjaan Utama: Tim Pengembang MBO (Konsultan)
*Dasar Rujukan: Dokumen Arsitektur & Analisis Kesenjangan Mobile ([FITUR_DAN_API.md](file:///d:/sso_jos/FITUR_DAN_API.md))*

Tim Pengembang MBO bertanggung jawab penuh atas perancangan, pengembangan, pengujian, dan penjaminan kualitas aplikasi **JOSS Mobile (Cross-Platform Flutter)** dari hulu ke hilir:

| No | Modul / Pilar Pekerjaan | Komponen yang Dibangun MBO | Deskripsi Teknis & Output Deliverables |
|:---:|---|---|---|
| **1** | **Fondasi Arsitektur & State Management** | *Clean Architecture* & BLoC Pattern | Membangun struktur 3 lapis (*Presentation, Domain, Data*), *Dependency Injection* (`get_it` & `injectable`), serta penanganan galat fungsional (`fpdart` *Either Failure*). |
| **2** | **Keamanan & Enkripsi Kredensial** | *Secure Storage* & Binarization | Implementasi penyimpanan sesi Keycloak ke *Android KeyStore / iOS Keychain* via `flutter_secure_storage` serta pengaburan kode rahasia (`KEYCLOAK_CLIENT_SECRET`) via `envied`. |
| **3** | **Autentikasi SSO Keycloak Terpusat** | `AuthBloc` & OIDC ROPC Flow | Integrasi login OAuth 2.0 ke `https://sso-v2.jombangkab.go.id`, pengelolaan token (`access_token`, `refresh_token`), *auto-login*, interceptor auto-refresh, dan pencabutan sesi (*logout*). |
| **4** | **Pendaftaran Warga & e-KYC 3 Langkah `🆕 [UPDATE v1.1]`** | `RegistrationBloc` & `KycBloc` | Membangun alur 3 langkah formulir (1: Data diri, Kontak WA format `+62`/`08` & Sandi; 2: Alamat dinamis; 3: Unggah berkas KTP & Selfie + S&K) dan integrasi multipart ke `micro-joss-daftar`. |
| **5** | **Integrasi Cascading Master Wilayah** | `WilayahBloc` | Integrasi API hierarkis master wilayah (`micro-wilayah-administratif`) dari Provinsi $\rightarrow$ Kabupaten $\rightarrow$ Kecamatan $\rightarrow$ Kelurahan secara real-time. |
| **6** | **Katalog Menu & Pelacak Akses** | `ServicesBloc` | Menampilkan direktori layanan dan kategori dari `micro-joss-menu`, filter pencarian instan (*real-time search*), serta mencatat analitik klik via `POST /counter`. |
| **7** | **In-App WebView SSO Gateway** | `flutter_inappwebview` | Membuka portal web eksternal/OPD di dalam aplikasi dengan penyuntikan token SSO otomatis (`/mobile?token=<access_token>`) saat `authBypassMobile == true`. |
| **8** | **Penerima Push & Pusat Notifikasi `🆕 [UPDATE v1.1]`** | `NotificationBloc` & `NotificationListBloc` | Integrasi Firebase Messaging (FCM Dual-Mode: Broadcast & Personal), *high importance channel* lokal, pengelompokan tanggal, badge unread, serta tombol aksi dokumen (`Bukti Pengambilan`, `Unduh PDF`, `Lihat Berkas`). |
| **9** | **Modul E-Office ASN (Khusus Pegawai) `🆕 [UPDATE v1.1]`** | Modul E-Office Flutter | Antarmuka khusus pegawai (`ROLE_ASN`) meliputi: Presensi (*Read-Only* histori), Aktivitas (input/detail RHK/ubah/hapus), Verifikasi Aktivitas (khusus Kepala Bidang; *disabled* untuk Staff), dan TPP (render respons HTML dinamis dari API). |
| **10** | **Modul Presensi Non-ASN `🆕 [UPDATE v1.1]`** | Modul Presensi GPS & Swafoto | Khusus Tenaga Kerja Non-ASN (`ROLE_NON_ASN`): peta GPS, status `GPS Sudah/Belum Aktif`, geofencing radius kantor, Anti-Fake GPS & Anti-Root, kamera swafoto + pratinjau, *clock-in*/*clock-out*, dan sheet rekap riwayat presensi. |
| **10** | **Modul Publik: Berita, POI & Call 112 `🆕 [UPDATE v1.1]`** | Modul Berita, POI Map & `url_launcher` | Feeds berita *Kabar Jombang* (pencarian & filter tanggal/jenis), peta interaktif POI dengan tombol *Rute ke Sana* ke Google Maps, serta tombol darurat *Call 112* dengan pop-up konfirmasi sebelum membuka dialer OS. |
| **11** | **Dashboard, UI/UX & Profil Dinamis** | Beranda & AppSidebar Drawer | Antarmuka responsif (Light Mode standar), banner status KYC, grid layanan terpopuler, dan header adaptif profil warga/ASN. |
| **12** | **Alih Pengetahuan (ToT)** | Workshop & Evaluasi Teknis | Melatih programmer Kominfo mengenai pemeliharaan source code Flutter, BLoC, dan manajemen token Keycloak. |

---

### 13.2. Pemetaan Tugas Rumah (PR): Tim Programmer Diskominfo Kabupaten Jombang
*Dasar Rujukan: Isian Resmi Kuesioner oleh Kabid Aptika Diskominfo (R. Witcaksono Setyo Putro)*

Guna mendukung berjalannya modul-modul native dan integrasi portal secara utuh, pihak **Dinas Kominfo Jombang (Sdr. Irfan & Tim Teknis)** memiliki PR untuk menyiapkan aspek backend, database, dan perizinan:

| No | Komponen Kebutuhan | Uraian Tugas Rumah (PR) Tim Diskominfo Jombang | Status Saat Ini | Target Penyelesaian |
|:---:|---|---|:---:|:---:|
| **PR-01** | **Backend API E-Office Native** | Menyediakan endpoint REST API untuk: (1) Rekap presensi pegawai, (2) Catatan aktivitas, (3) Input aktivitas kerja, (4) Verifikasi aktivitas bawahan, dan (5) Rincian TPP bulanan. | Belum Tersedia | Selesai bertahap (Sprint 3–4) |
| **PR-02** | **Backend Dispatcher Push Notifikasi** | Menyiapkan endpoint penyimpan FCM token pengguna (`user_id` / NIK / NIP $\leftrightarrow$ device token) dan modul backend pengirim notifikasi dari server Pemkab ke Firebase. | Belum Tersedia | Sprint 2 |
| **PR-03** | **Data Master Call Center 112 & Kontak** | Menyediakan daftar nomor kontak darurat (Call Center 112 Jombang Siaga, Damkar, BPBD, RSUD, Polisi, dan dinas teknis) untuk modul Button Telepon. | Belum Tersedia | Sprint 1 |
| **PR-04** | **REST API Feed Berita Resmi** | Membuka/menyediakan endpoint JSON berita dari portal `jombangkab.go.id` (judul, thumbnail, kategori, tanggal terbit, konten artikel lengkap). | Belum Tersedia | Sprint 2 |
| **PR-05** | **Data Master & API Point-of-Interest (POI)** | Menyediakan master data titik fasilitas publik dan wisata di Jombang (nama, alamat, koordinat Latitude & Longitude, foto, dan kategori fasilitas). | Belum Tersedia | Sprint 3 |
| **PR-06** | **Penerima SSO Bypass Web OPD** | Menyesuaikan aplikasi web eksisting (E-Office Web, E-Monev, E-Cloud, Talenta) agar mampu menerima parameter `/mobile?token=...`, memvalidasi ke Keycloak, dan membuat sesi login web. | Dalam Penjajakan | Sprint 2–3 |
| **PR-07** | **Sinkronisasi User Mapping Database OPD** | Menambahkan kolom referensi `keycloak_id` atau relasi NIP/NIK pada tabel pengguna di database lokal masing-masing aplikasi OPD. | Dalam Penjajakan | Sprint 2–3 |
| **PR-08** | **Akun Google Play & Apple Developer** | Menyiapkan akun developer organisasi instansi atas nama Pemkab Jombang (verifikasi D-U-N-S Number Apple & Google Play Console) untuk publikasi rilis. | Proses Verifikasi | Sprint 4 |

---

### 13.3. Matriks Kebutuhan Fungsional Lengkap (FR-01 s/d FR-30) `🆕 [UPDATE v1.1]`

Matriks ini merangkum seluruh fungsionalitas sistem yang menggabungkan implementasi aplikasi mobile oleh MBO dan pemenuhan PR backend oleh Diskominfo:

| Kode Kebutuhan | Nama Fitur / Modul | Deskripsi Fungsionalitas | Penanggung Jawab | Prioritas |
|---|---|---|:---:|:---:|
| **FR-01** | Login SSO Keycloak | Autentikasi OAuth 2.0 ROPC grant ke server Keycloak (`sso-v2.jombangkab.go.id`). | **MBO (Mobile)** | **High** |
| **FR-02** | Refresh Token Otomatis | Peremajaan token transparan di latar belakang sebelum kedaluwarsa. | **MBO (Mobile)** | **High** |
| **FR-03** | Penyimpanan Kredensial Aman | Kredensial sesi disimpan di KeyStore Android / Keychain iOS. | **MBO (Mobile)** | **High** |
| **FR-04** | Pendaftaran Warga 3 Langkah `🆕 [UPDATE v1.1]` | Formulir registrasi 3 langkah: (1) Data diri, kontak WA & sandi, (2) Domisili berjenjang, (3) Berkas KYC & persetujuan S&K. | **MBO (Mobile)** | **High** |
| **FR-05** | Cascading Master Wilayah | Pengambilan dinamis Provinsi $\rightarrow$ Kabupaten $\rightarrow$ Kecamatan $\rightarrow$ Kelurahan. | **MBO (Mobile)** | **High** |
| **FR-06** | Unggah Dokumen KYC | Kompresi dan upload berkas foto KTP serta foto selfie wajah via multipart. | **MBO (Mobile)** | **High** |
| **FR-07** | Banner & Status KYC | Menampilkan status verifikasi akun (Belum, Menunggu, Terverifikasi, Ditolak). | **MBO (Mobile)** | **High** |
| **FR-08** | Beranda & Profil Dinamis | Sapaan, kartu status KYC, dan tampilan adaptif Nama, NIP, Jabatan, OPD bagi ASN. | **MBO (Mobile)** | **High** |
| **FR-09** | Grid Layanan Populer | Grid 8 pintasan layanan publik paling sering diakses di Kabupaten Jombang. | **MBO (Mobile)** | **High** |
| **FR-10** | Direktori Katalog Layanan | Katalog lengkap layanan OPD terfilter berdasarkan kategori bidang. | **MBO (Mobile)** | **High** |
| **FR-11** | In-App WebView SSO Bypass | Membuka web dinas dengan injeksi token otomatis (`?token=<access_token>`). | **MBO & Kominfo** | **High** |
| **FR-12** | Pelacak Akses (Counter) | Pencatatan statistik klik/akses warga ke `micro-joss-menu/counter`. | **MBO (Mobile)** | **Medium** |
| **FR-13** | Registrasi & Unlink Token FCM | Mengambil token FCM perangkat, mendaftarkan ke backend saat login, dan memutus relasi saat logout. | **MBO & Kominfo** | **High** |
| **FR-14** | Notifikasi Lokal Heads-Up | Menampilkan notifikasi prioritas tinggi saat aplikasi berada di foreground. | **MBO (Mobile)** | **High** |
| **FR-15** | Pusat Notifikasi & Aksi Berkas `🆕 [UPDATE v1.1]` | Layar notifikasi terkelompok tanggal (`HARI INI`/`KEMARIN`), dot badge Beranda, serta tombol aksi dokumen (`Bukti Pengambilan`, `Unduh PDF`, `Lihat Berkas`). | **MBO (Mobile)** | **Medium** |
| **FR-16** | Reset Sandi via Link Keycloak `🆕 [UPDATE v1.1]` | Permohonan lupa kata sandi melalui tautan resmi email Keycloak (*single-use & expiring link*). | **MBO & Kominfo** | **Medium** |
| **FR-17** | Layar Profil Pengguna | Informasi akun terperinci warga/ASN dan status identitas kependudukan digital. | **MBO (Mobile)** | **High** |
| **FR-18** | Tautan Kebijakan Privasi | Menampilkan dokumen hukum privasi dan syarat ketentuan via webview. | **MBO (Mobile)** | **High** |
| **FR-19** | Integrasi Helpdesk Pemkab | Akses pintas ke portal tiket bantuan `helpdesk.jombangkab.go.id`. | **MBO (Mobile)** | **Medium** |
| **FR-20** | Tentang Aplikasi & Versi | Layar About dengan info versi rilis, logo resmi Pemkab, dan hak cipta. | **MBO (Mobile)** | **Low** |
| **FR-21** | Obfuscation Rahasia Aplikasi | Pengaburan client secret Keycloak ke format biner menggunakan `envied`. | **MBO (Mobile)** | **High** |
| **FR-22** | Modul E-Office: Presensi Read-Only & Aktivitas `🆕 [UPDATE v1.1]` | Khusus ASN: Rekap/histori Presensi (*read-only*, tanpa absen) serta Aktivitas (list, detail RHK, tambah dengan batasan tanggal, ubah, hapus). | **MBO & Kominfo** | **High** |
| **FR-23** | Modul Native Push Notification | Penanganan dan penerimaan pesan seketika (Broadcast Topic & Personal User ID) dari backend Pemkab ke ponsel. | **MBO & Kominfo** | **High** |
| **FR-24** | Modul Native BUTTON TELEPON `🆕 [UPDATE v1.1]` | Tombol `Call 112` di navigasi bawah yang memunculkan pop-up konfirmasi terlebih dahulu lalu membuka Phone Dialer OS (`tel:112`). | **MBO & Kominfo** | **High** |
| **FR-25** | Modul Native Berita Kabar Jombang `🆕 [UPDATE v1.1]` | Carousel Beranda (*Kabar Jombang Hari Ini*), daftar berita `jombangkab.go.id`, pencarian, filter `Jenis Berita` & rentang `Tanggal`, dan Detail Berita. | **MBO & Kominfo** | **High** |
| **FR-26** | Modul Native Point-of-Interest (POI) `🆕 [UPDATE v1.1]` | Peta interaktif lokasi POI dengan chip kategori, pencarian, bottom sheet detail + galeri, dan tombol *Rute ke Sana* ke Google Maps. | **MBO & Kominfo** | **Medium** |
| **FR-27** | Integrasi Web SSO Eksisting | SSO Bypass ke sistem web eksisting daerah (E-Office, E-Monev, E-Cloud, Talenta). | **MBO & Kominfo** | **High** |
| **FR-28** | Modul E-Office: Verifikasi Aktivitas Bawahan `🆕 [UPDATE v1.1]` | Khusus Role **Kepala Bidang**: Daftar bawahan, capaian poin bulanan, verifikasi satuan & *bulk* (`Setujui`/`Tolak` + catatan). Tombol **disabled** untuk Role Staff. | **MBO & Kominfo** | **High** |
| **FR-29** | Modul E-Office: TPP HTML Dinamis `🆕 [UPDATE v1.1]` | Khusus ASN: Memanggil API TPP Pemkab Jombang dengan Bearer Token dan me-render respons **HTML dinamis** agar format rincian fleksibel. | **MBO & Kominfo** | **High** |
| **FR-30** | Modul Native Presensi Non-ASN `🆕 [UPDATE v1.1]` | Khusus Tenaga Kerja Non-ASN: Peta GPS, geofencing radius, Anti-Fake GPS/Root, swafoto verifikasi *clock-in*/*clock-out* beserta pratinjau, dan rekap riwayat presensi. | **MBO & Kominfo** | **High** |

---

## 14. ATURAN BISNIS (BUSINESS RULES)

Setiap fungsi dan logika dalam aplikasi JOSS Mobile terikat pada aturan bisnis baku (*business rules*) berikut:

### 14.1. Aturan Identitas, Akun & Registrasi KYC
* **`[BR-01]` Keunikan NIK:** Nomor Induk Kependudukan (NIK) bersifat unik dan wajib tepat 16 digit numerik. Satu NIK hanya dapat terdaftar pada satu akun Keycloak aktif di ekosistem JOSS.
* **`[BR-02]` Validasi Nomor WhatsApp:** Nomor telepon seluler wajib berupa format nomor seluler aktif Indonesia (diawali kode negara `+62` atau awalan lokal `08`) dengan panjang antara 10 hingga 15 digit.
* **`[BR-03]` Standar Dokumen KYC:** Berkas foto fisik KTP dan foto swafoto (*selfie*) wajib memiliki orientasi tegak, tidak buram, berformat gambar resmi (`.jpg`, `.jpeg`, `.png`), dengan ukuran maksimal berkas 5 Megabyte per dokumen.
* **`[BR-04]` Hak Akses Warga Belum Verifikasi:** Akun yang baru mendaftar (berstatus *Belum Terverifikasi* atau *Menunggu Verifikasi*) tetap dapat mengakses katalog informasi publik umum, namun dibatasi untuk layanan yang mensyaratkan tanda tangan digital atau transaksi berkas kependudukan resmi hingga status KYC disahkan.

### 14.2. Aturan Keamanan Sesi, Token & Enkripsi Kredensial
* **`[BR-05]` Batas Masa Aktif Token (Token Lifespan):** *Access token* memiliki masa berlaku terbatas sesuai konfigurasi Realm Keycloak Jombang (standar: 5 hingga 15 menit). *Refresh token* memiliki masa berlaku hingga 30 hari (*offline access*).
* **`[BR-06]` Mekanisme Refresh Proaktif:** Aplikasi wajib memperbarui *access token* ke server Keycloak secara otomatis sebelum batas kedaluwarsa tercapai tanpa meminta input ulang dari pengguna.
* **`[BR-07]` Pembersihan Data Saat Logout:** Tindakan logout mewajibkan pemanggilan endpoint pencabutan sesi di Keycloak serta penghapusan seluruh data token yang tersimpan di brankas perangkat secara permanen.
* **`[BR-08]` Penanganan Akun Terkunci:** Apabila pengguna salah memasukkan kata sandi sebanyak 5 kali berturut-turut, Keycloak akan mengunci akun sementara selama 15 menit guna mencegah serangan *brute-force*.

### 14.3. Aturan Akses Katalog & SSO In-App WebView Bypass
* **`[BR-09]` Otorisasi Bypass Mobile:** Parameter penyuntikan token SSO (`/mobile?token=...`) hanya berlaku untuk URL layanan web OPD yang secara eksplisit terdaftar di database `micro-joss-menu` dengan bendera `authBypassMobile = true`.
* **`[BR-10]` Whitelist Domain Daerah:** In-App WebView dilarang menyuntikkan token otorisasi ke situs web di luar subdomain resmi Pemerintah Kabupaten Jombang (`*.jombangkab.go.id`) untuk mencegah kebocoran token (*token leakage*).

### 14.4. Aturan Penyiaran Notifikasi & Kanal Pengaduan
* **`[BR-11]` Otoritas Pengiriman Broadcast:** Notifikasi masal pengumuman daerah hanya dapat dipicu oleh administrator terverifikasi di Bidang IKP atau Aptika Diskominfo Jombang.
* **`[BR-12]` Kebijakan DND (Do Not Disturb):** Notifikasi pengumuman non-darurat dibatasi pengirimannya antara pukul 07.00 WIB hingga 21.00 WIB guna menjaga kenyamanan pengguna.

### 14.5. Aturan Bisnis Modul E-Office ASN (Khusus Pegawai) `🆕 [UPDATE v1.1]`
* **`[BR-13]` Akses Eksklusif Pegawai/ASN:** Seluruh modul **E-Office** hanya boleh diakses oleh pengguna yang terotentikasi sebagai Pegawai/ASN (`ROLE_ASN`). Pengguna umum (`ROLE_WARGA_UNVERIFIED` / `ROLE_WARGA_VERIFIED`) tidak diperbolehkan membuka menu maupun endpoint API E-Office.
* **`[BR-14]` Pemisahan Role Kepala Bidang vs Staff:** Fitur **Verifikasi Aktivitas** hanya aktif bagi **Kepala Bidang / Atasan** (`ROLE_ASN_KABID`). Bagi pegawai **Staff / Non-Atasan** (`ROLE_ASN_STAFF`), tombol Verifikasi Aktivitas wajib berstatus **disabled** pada antarmuka dan API verifikasi wajib menolak permintaan dengan `403 Forbidden`.
* **`[BR-15]` Modul Presensi Bersifat Read-Only:** Modul **Presensi** pada E-Office Mobile hanya menampilkan status hari ini dan rekap/histori kehadiran bulanan (*view-only*) tanpa aksi pengajuan absensi masuk/pulang.
* **`[BR-16]` Batasan Input, Ubah & Hapus Aktivitas:** Pegawai hanya dapat menginput aktivitas pada rentang tanggal aktif yang ditetapkan oleh aturan unit kerja, dan aksi **Ubah** / **Hapus** hanya tersedia selama aktivitas masih berstatus **`Menunggu verifikasi`**. Aktivitas yang sudah **`Disetujui`** atau **`Ditolak`** terkunci dan hanya menampilkan **`Catatan Verifikator`**.
* **`[BR-17]` Render HTML Dinamis pada TPP:** Tampilan rincian **TPP** tidak di-*hardcode* struktur tabelnya di aplikasi mobile, melainkan langsung me-render respons **HTML** yang dikembalikan oleh API Pemkab Jombang agar penyesuaian komponen perhitungan dapat dilakukan secara dinamis dari sisi server.
* **`[BR-18]` Akses Eksklusif & Keamanan Presensi Non-ASN:** Modul **Presensi Non-ASN** hanya dapat diakses oleh **Tenaga Kerja Non-ASN** (`ROLE_NON_ASN`), mewajibkan GPS aktif di dalam radius geofencing penempatan, swafoto verifikasi *real-time*, serta wajib memblokir perangkat terdeteksi *Fake GPS / Mock Location* atau *Root / Custom ROM*.

### 14.6. Aturan Bisnis Modul Berita, POI & Button Telepon 112 `🆕 [UPDATE v1.1]`
* **`[BR-19]` Konfirmasi Pop-up Call 112:** Penekanan tombol **`Call 112`** pada Bottom Navigation Bar tidak boleh langsung memicu panggilan suara secara otomatis; aplikasi wajib menampilkan pop-up dialog konfirmasi (`Ya` / `Batal`) terlebih dahulu sebelum membuka Phone Dialer bawaan OS (`tel:112`).
* **`[BR-20]` Navigasi POI melalui Google Maps:** Modul **Direktori POI** menampilkan peta interaktif, kategori, pencarian, dan detail tempat beserta galeri foto; navigasi rute (*turn-by-turn*) didelegasikan ke aplikasi **Google Maps** eksternal (atau fallback browser Google Maps) melalui tombol **`Rute ke Sana`** berbekal koordinat `latitude` & `longitude` resmi dari Diskominfo.

---

## 15. JENIS PENGGUNA

Profil pengguna sistem JOSS Mobile dikelompokkan ke dalam 7 peran utama (*roles*) `🆕 [UPDATE v1.1]`:

| No | Jenis Pengguna | Nama Peran (Role) | Deskripsi Tanggung Jawab & Karakteristik |
|---|---|---|---|
| 1 | **Masyarakat Umum (Belum KYC)** | `ROLE_WARGA_UNVERIFIED` | Penduduk yang telah mendaftarkan akun dasar namun belum mengunggah atau dokumen KYC-nya masih dalam proses verifikasi. Dapat melihat informasi umum, berita, POI, Call 112, dan katalog layanan publik. |
| 2 | **Masyarakat Terverifikasi (KYC Verified)** | `ROLE_WARGA_VERIFIED` | Warga Kabupaten Jombang yang NIK dan dokumen fisik KTP-nya telah diverifikasi oleh Diskominfo. Berhak mengakses seluruh layanan publik terpadu, SSO bypass ke web OPD publik, berita, POI, dan Call 112 (tidak memiliki akses E-Office ASN maupun Presensi Non-ASN). |
| 3 | **Tenaga Kerja Non-ASN Pemkab Jombang** | `ROLE_NON_ASN` | Pegawai non-ASN / kontrak di lingkungan Pemkab Jombang. Memiliki akses layanan publik ditambah akses modul **Presensi Non-ASN** (GPS geofencing, swafoto masuk/pulang, dan riwayat presensi). |
| 4 | **Pegawai / Staff ASN Pemkab Jombang** | `ROLE_ASN` / `ROLE_ASN_STAFF` | Aparatur Sipil Negara non-atasan di lingkungan Pemkab Jombang. Memiliki akses layanan publik + akses **E-Office** (Presensi *read-only*, Aktivitas input/ubah/hapus, TPP HTML), namun tombol **Verifikasi Aktivitas** dalam kondisi **disabled**. |
| 5 | **Kepala Bidang / Atasan ASN** | `ROLE_ASN_KABID` | Pejabat/atasan ASN di lingkungan Pemkab Jombang. Memiliki seluruh hak akses Staff ditambah hak aktif modul **Verifikasi Aktivitas** untuk meninjau, menyetujui, atau menolak aktivitas bawahan (satuan maupun *bulk*). |
| 6 | **Admin / Verifikator Diskominfo** | `ROLE_ADMIN_VERIFIKATOR` | Petugas teknis Diskominfo yang bertugas memvalidasi kelayakan berkas KYC warga, mengelola katalog layanan di portal, serta memantau operasional aplikasi. |
| 7 | **Super Administrator Sistem** | `ROLE_SUPERADMIN` | Administrator senior Bidang Aptika Diskominfo yang memegang otoritas penuh manajemen Realm Keycloak, kredensial OAuth, penyiaran notifikasi global, dan konfigurasi server. |

---

## 16. HAK AKSES PENGGUNA

Matriks otorisasi berikut menguraikan hak akses pengguna terhadap setiap modul fitur utama dengan notasi CRUD (*Create, Read, Update, Delete*):

| No | Modul / Fitur Aplikasi | Warga Belum KYC | Warga Terverifikasi | Tenaga Kerja Non-ASN | Staff ASN | Kepala Bidang ASN | Admin Verifikator | Superadmin |
|---|---|---|---|---|---|---|---|---|
| 1 | **Registrasi Akun Baru** | C | - | - | - | - | - | - |
| 2 | **Unggah Berkas KYC (KTP/Selfie)**| C, U | R | R | - | - | - | - |
| 3 | **Login, Reset Sandi & Sesi SSO** | R, U | R, U | R, U | R, U | R, U | R, U | R, U, D |
| 4 | **Katalog Layanan, Berita & POI** | R | R | R | R | R | C, R, U, D | C, R, U, D |
| 5 | **Button Telepon (Call 112)** | R | R | R | R | R | R | R |
| 6 | **In-App WebView SSO Bypass** | - | R (Layanan Publik) | R (Publik + Non-ASN) | R (Publik + ASN) | R (Publik + ASN) | R | R |
| 7 | **Pusat Notifikasi & Aksi Berkas** | R | R | R | R | R | C, R | C, R, U, D |
| 8 | **Presensi Non-ASN (GPS & Swafoto)** | - | - | C, R | - | - | - | R |
| 9 | **E-Office: Presensi (Read-Only) & TPP HTML** | - | - | - | R | R | - | R |
| 10 | **E-Office: Aktivitas Pegawai** | - | - | - | C, R, U, D | C, R, U, D | - | R |
| 11 | **E-Office: Verifikasi Aktivitas Bawahan** | - | - | - | - *(Disabled)* | R, U *(Approve/Tolak)* | - | R |
| 12 | **Verifikasi / Approval KYC Warga** | - | - | - | - | - | R, U | R, U, D |
| 13 | **Pengaturan Profil Akun** | R, U | R, U | R, U | R, U | R, U | R, U | R, U, D |
| 14 | **Broadcast Notifikasi Daerah** | - | - | - | - | - | C, R | C, R, U, D |
| 15 | **Audit Log & Analitik Akses** | - | - | - | - | - | R | R, D |

*Keterangan: C = Create; R = Read; U = Update; D = Delete; (-) = Tidak Memiliki Hak Akses.*

---

## 17. JENIS DATA YANG DIKELOLA

| No | Entitas / Parameter Data | Sumber Data | Klasifikasi Data | Kebijakan Retensi & Penyimpanan |
|---|---|---|---|---|
| 1 | **Data Identitas Pribadi** (NIK, Nama Lengkap, Jenis Kelamin, Tempat/Tanggal Lahir) | Input Pengguna (Divalidasi Dukcapil) | **Sangat Rahasia (Sensitif)** | Disimpan terenkripsi di database microservice profil dan atribut Keycloak. |
| 2 | **Data Kontak** (Alamat Email, Nomor WhatsApp/Seluler) | Input Pengguna | **Rahasia** | Disimpan di database pendaftaran untuk keperluan komunikasi akun dan notifikasi resmi. |
| 3 | **Dokumen Kependudukan** (Foto Fisik KTP & Swafoto/Selfie Wajah) | Kamera / Galeri Pengguna | **Sangat Rahasia** | Disimpan dalam *Object Storage* aman yang terisolasi dengan akses terbatas bertanda tangan digital (*signed URL*). |
| 4 | **Kredensial Autentikasi** (Password Hash, Salt) | Keycloak SSO Server | **Sangat Rahasia** | Disimpan menggunakan algoritma hashing modern (Argon2 / PBKDF2 with SHA-512) di server Keycloak. |
| 5 | **Token Sesi Mobile** (`access_token`, `refresh_token`) | Keycloak OAuth Endpoint | **Rahasia** | Disimpan sementara di *Secure Storage* perangkat; dihapus permanen saat sesi berakhir. |
| 6 | **Data Alamat Domisili** (Provinsi, Kab, Kec, Kel, RT, RW, Kode Pos) | Input Pengguna & Master Wilayah | **Terbatas** | Digunakan untuk pemetaan demografis layanan kependudukan daerah. |
| 7 | **Identitas Perangkat** (FCM Token, Versi OS, Model Ponsel) | SDK Firebase & OS | **Internal / Teknis** | Digunakan khusus untuk transmisi *push notification* dan analitik performa aplikasi. |
| 8 | **Katalog Layanan Publik** (Nama Layanan, Ikon, Kategori, Deskripsi, URL) | Database Menu Diskominfo | **Publik Terbuka** | Informasi publik yang dapat diakses oleh seluruh masyarakat umum. |

---

## 18. PENGELOLAAN DATA PRIBADI (PRIVACY MANAGEMENT)

Sesuai dengan amanat **Undang-Undang Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU PDP)**, Pemerintah Kabupaten Jombang menetapkan kebijakan perlindungan data yang ketat dalam operasional JOSS Mobile.

### 18.1. Komitmen Perlindungan Data Pribadi
Pemerintah Kabupaten Jombang bertindak sebagai **Pengendali Data Pribadi** (*Data Controller*). Pemerintah berkomitmen menjaga kerahasiaan, keutuhan, dan ketersediaan data pribadi warga, serta menjamin bahwa data yang dikumpulkan semata-mata dimanfaatkan untuk kepentingan penyelenggaraan pelayanan publik resmi.

### 18.2. Lingkup Data yang Dikelola
Data yang dikelola mencakup data pribadi umum (nama lengkap, jenis kelamin, alamat domisili) dan data pribadi spesifik/sensitif (NIK, data biometrik/foto wajah, serta data dokumen kependudukan).

### 18.3. Prinsip Pemrosesan Data
1. **Dasar Hukum & Persetujuan Sah (*Consent*):** Pemrosesan data dilakukan atas dasar persetujuan eksplisit dari pemilik data pribadi melalui klausul persetujuan Syarat & Ketentuan pada Langkah ke-3 pendaftaran.
2. **Pembatasan Tujuan (*Purpose Limitation*):** Data NIK dan foto KTP hanya digunakan untuk memvalidasi keaslian pemohon layanan dan dilarang diserahkan kepada pihak komersial mana pun.
3. **Minimasi Data (*Data Minimization*):** Aplikasi hanya meminta data yang mutlak diperlukan untuk keperluan administrasi pelayanan pemerintahan.
4. **Akurasi Data (*Data Accuracy*):** Pengguna diberikan hak untuk memperbarui informasi kontak dan alamat jika terjadi perubahan domisili.

### 18.4. Keamanan & Konfidensialitas
1. **Enkripsi dalam Transit (*In-Transit Encryption*):** Seluruh komunikasi data antara aplikasi JOSS Mobile, gateway API, microservice, dan server SSO wajib melalui protokol aman HTTPS dengan standar TLS 1.3.
2. **Enkripsi saat Diam (*At-Rest Encryption*):** Kredensial lokal dienkripsi di level perangkat keras menggunakan AES-256 via *flutter_secure_storage*. Berkas citra KTP di server disimpan dalam media penyimpanan terenkripsi.
3. **Pemberitahuan Insiden:** Apabila terjadi kegagalan pelindungan data pribadi (insiden siber), Pengendali Data wajib menyampaikan pemberitahuan tertulis kepada pemilik data pribadi dan lembaga terkait (BSSN / Kominfo) dalam waktu maksimal $3 \times 24$ jam.

---

## 19. INTEGRASI DATA DAN SISTEM

Arsitektur JOSS Mobile dirancang sebagai simpul pengikat (*hub*) yang menghubungkan ekosistem microservice Pemerintah Kabupaten Jombang dan pihak ketiga:

```mermaid
flowchart TD
    subgraph Client ["Aplikasi Klien Mobile"]
        JM["Aplikasi JOSS Mobile - Flutter"]
    end

    subgraph Internal ["Ekosistem Internal Pemkab Jombang"]
        KC["Keycloak SSO Server<br>Realm: jombangkab, Client: joss-mobile"]
        PROF["Microservice Profil JOSS"]
        REG["Microservice Pendaftaran dan KYC"]
        MENU["Microservice Menu Layanan"]
        WIL["Microservice Wilayah Administratif"]
        OPD["Portal Web Layanan OPD"]
        HD["Portal Helpdesk Pemkab"]
    end

    subgraph Eksternal ["Layanan Eksternal dan Pihak Ketiga"]
        FCM["Firebase Cloud Messaging"]
        STORE["Google Play Store dan Apple App Store"]
    end

    JM -->|Autentikasi Token OAuth| KC
    KC -->|Respons Sesi dan Profil| JM
    JM -->|REST API Profil Warga| PROF
    JM -->|Unggah Multipart KYC| REG
    JM -->|Katalog Menu dan Counter| MENU
    JM -->|Master Wilayah Cascading| WIL
    JM -->|In-App Webview SSO Bypass| OPD
    JM -->|Pusat Bantuan Webview| HD
    JM -->|Sinkronisasi Token FCM| FCM
    FCM -->|Push Notifikasi Perangkat| JM
    STORE -.->|Distribusi Rilis Aplikasi| JM
```

### 19.1. Integrasi Sistem Internal Pemkab Jombang
1. **Keycloak Identity Provider:** Menjadi repositori terpusat akun ASN dan warga Kabupaten Jombang, termasuk alur pemulihan kata sandi via tautan email resmi.
2. **Microservice Profil:** Menyediakan data demografi terpadu pengguna untuk ditampilkan pada antarmuka aplikasi.
3. **Microservice Pendaftaran & KYC:** Mengelola alur pendaftaran 3 tahap, penyimpanan citra KTP/selfie, dan status pengesahan akun.
4. **Microservice Menu & Analitik:** Menyediakan katalog dinamis daftar layanan publik dan mencatat statistik klik pengguna.
5. **Microservice Wilayah Administratif:** Menyediakan data master provinsi, kabupaten, kecamatan, dan kelurahan di Indonesia.
6. **Backend API E-Office ASN:** Menyediakan endpoint histori Presensi (*read-only*), CRUD Aktivitas & RHK, Verifikasi Aktivitas khusus Kepala Bidang, serta API TPP yang mengembalikan format **HTML dinamis**.
7. **Backend API Presensi Non-ASN:** Menyediakan endpoint status presensi hari ini, `clock-in`/`clock-out` berbasis koordinat geofencing dan swafoto, serta riwayat kehadiran Tenaga Kerja Non-ASN.
7. **API Berita Daerah & Master Data POI:** Menyediakan feed berita resmi `jombangkab.go.id/berita` beserta filter kategori/tanggal serta data master koordinat lokasi fasilitas/wisata Kabupaten Jombang.
8. **Sistem Web OPD Terintegrasi:** Menerima pengalihan pengguna melalui *In-App WebView* dengan parameter token aktif `/mobile?token=<access_token>`.

### 19.2. Integrasi Eksternal & Layanan Pihak Ketiga
1. **Firebase Cloud Messaging (FCM):** Infrastruktur perutean dan penyiaran notifikasi (Broadcast Topic & Personal) ke jutaan perangkat mobile secara efisien dan hemat daya baterai.
2. **Google Maps & Phone Dialer OS (`url_launcher`):** Peluncuran navigasi rute tujuan POI langsung ke Google Maps (`lat/lng`) serta pembukaan Phone Dialer bawaan OS (`tel:112`) setelah konfirmasi pop-up Call Center 112.
3. **Toko Aplikasi Resmi (Google Play Console & Apple Developer):** Jalur distribusi rilis resmi aplikasi biner (APK/AAB dan IPA) dengan kepatuhan terhadap kebijakan privasi Google dan Apple.

---

## 20. DAMPAK TERHADAP SDM & PROGRAM ALIH PENGETAHUAN (TOT)

### 20.1. Dampak Terhadap SDM Aparatur
Penerapan JOSS Mobile mengubah pola kerja aparatur pemerintahan di lingkungan Diskominfo dan OPD dari pelayanan administrasi fisik yang lambat menjadi pengawasan digital yang responsif.

### 20.2. Peningkatan Efisiensi Kerja Operasional
1. Mengurangi antrean fisik di loket dinas karena warga dapat mengajukan dan memantau layanan dari rumah.
2. Mengurangi beban staf penerima tamu (*front office*) dalam menjawab pertanyaan berulang mengenai persyaratan dan status permohonan.

### 20.3. Transformasi Peran & Tanggung Jawab
* **Admin Diskominfo:** Bertransformasi menjadi operator penjamin mutu identitas digital (Verifikator KYC) dan pengawas lalu lintas integrasi sistem.
* **Staf Helpdesk:** Mengelola kanal pengaduan terpusat melalui WhatsApp Center dan tiket digital Helpdesk Pemkab Jombang.

### 20.4. Program Transfer Knowledge & Evaluasi Teknis Mandiri
Guna memastikan kemandirian jangka panjang dan mencegah ketergantungan pada pihak ketiga, tim pengembang menyelenggarakan program *Training of Trainer* (ToT) intensif bagi tim internal Diskominfo:
1. **Peserta Program:** Minimal 2 orang programmer internal Diskominfo (fokus kode sumber Flutter, BLoC, dan integrasi API), 2 orang tim infrastruktur/sysadmin (arsitektur Keycloak SSO, manajemen realm, dan server staging/production), serta 1 orang koordinator helpdesk.
2. **Kurikulum Pembelajaran:**
   * Konfigurasi realm, klien, mapper, dan kebijakan keamanan token pada Keycloak SSO.
   * Pemeliharaan arsitektur *Clean Architecture* dan *BLoC State Management* pada Flutter.
   * Penanganan *token lifecycle*, *interceptor* Dio, dan *secure storage*.
   * Manajemen penyiaran notifikasi FCM dan perizinan perangkat.
   * Prosedur penandatanganan biner (*app signing*), pembuatan keystore rilis, dan penerbitan berkas rilis ke Google Play Store & Apple App Store.
3. **Evaluasi & Pengujian Kompetensi Mandiri:** Di akhir program, dilakukan uji kompetensi praktis (*hands-on assessment*) di mana tim internal Diskominfo melakukan simulasi modifikasi endpoint API, penambahan item layanan baru, serta perbaikan *bug* secara mandiri.

---

## 21. DAMPAK TERHADAP REGULASI DAN STANDAR OPERASIONAL PROSEDUR (SOP)

Implementasi JOSS Mobile memerlukan penyesuaian tata kelola dan penerbitan instrumen hukum di tingkat daerah:

1. **Penerbitan Surat Edaran / Instruksi Bupati tentang Integrasi Layanan Publik ke Portal JOSS:**
   Mewajibkan seluruh Kepala Organisasi Perangkat Daerah (OPD) untuk mendaftarkan layanan publik berbasis digital ke dalam katalog JOSS Mobile serta menyesuaikan gerbang autentikasi sistem masing-masing agar mendukung Keycloak SSO.
2. **Penyusunan SOP Verifikasi Identitas Digital (e-KYC):**
   Standardisasi waktu respon verifikasi dokumen KTP oleh petugas Diskominfo (maksimal $1 \times 24$ jam pada hari kerja) serta petunjuk teknis penilaian keabsahan foto swafoto pemohon.
3. **Penyusunan Dokumen Kebijakan Privasi Resmi (Privacy Policy):**
   Pengesahan dokumen kebijakan privasi resmi bertanda tangan Kepala Dinas Kominfo untuk dipublikasikan pada situs resmi Pemkab Jombang dan dicantumkan pada laman pendaftaran Google Play Store / Apple App Store.
4. **Pendaftaran Penyelenggara Sistem Elektronik (PSE) Lingkup Publik:**
   Penyelesaian administrasi pendaftaran aplikasi JOSS Mobile pada sistem Kementerian Komunikasi dan Informatika RI (Layanan PSE Publik) oleh Bidang Aptika.

---

## 22. ANALISIS RISIKO BISNIS DAN MITIGASI

| No | Kategori Risiko | Identifikasi Risiko | Dampak Terhadap Bisnis | Strategi Mitigasi Terencana |
|---|---|---|---|---|
| 1 | **Keamanan Siber** | Percobaan serangan *credential stuffing* atau *brute force* pada antarmuka login. | Akun pengguna berpotensi diretas; penurunan kepercayaan publik. | Menerapkan *rate limiting*, proteksi penguncian akun sementara pada Keycloak, dan uji penetrasi (*ITSA*) oleh Jombangkab-CSIRT. |
| 2 | **Kepatuhan Privasi** | Dugaan kebocoran data KTP atau swafoto warga di jaringan publik. | Sanksi hukum UU PDP dan rusaknya reputasi institusi Pemkab. | Seluruh data transit wajib HTTPS/TLS 1.3, berkas KYC disimpan dalam *storage* terisolasi berizin ketat, dan audit log akses berkala. |
| 3 | **Ketersediaan Layanan** | Server SSO Keycloak atau API mengalami *downtime* / kelebihan beban (*overload*). | Seluruh layanan daerah di mobile tidak dapat diakses serentak. | Implementasi arsitektur *high availability* (HA), alokasi server *staging*, pemantauan utilisasi CPU/RAM server secara real-time. |
| 4 | **Kendala Toko Aplikasi** | Penolakan (*rejection*) aplikasi saat peninjauan (*review*) oleh tim Google Play Store atau Apple App Store akibat isu privasi. | Keterlambatan jadwal peluncuran publik (*launch delay*). | Penyiapan akun instansi berbadan hukum resmi (D-U-N-S number Apple), penyiapan akun uji coba demo, serta kepatuhan penuh terhadap panduan Google/Apple. |
| 5 | **Resistensi Integrasi OPD**| Keterlambatan OPD dalam menyesuaikan skema database atau membuka akses API untuk SSO bypass. | Katalog layanan tidak bertambah atau terhambat fungsi bypass. | Penerbitan instruksi resmi pimpinan daerah serta penyediaan skrip pembantu dan pendampingan teknis oleh tim database Diskominfo. |
| 6 | **Tingkat Adopsi Rendah** | Masyarakat enggan beralih dari kebiasaan lama (datang langsung ke kantor dinas). | Investasi digital tidak mencapai target utilisasi maksimal. | Kampanye sosialisasi masif melalui media sosial resmi daerah, pembuatan video tutorial ramah warga, dan seremonial peluncuran oleh Bupati. |

---

## 23. KRITERIA KEBERHASILAN (KEY PERFORMANCE INDICATORS)

Tingkat keberhasilan pembangunan dan penerapan aplikasi JOSS Mobile Fase 2 diukur berdasarkan indikator kuantitatif dan kualitatif berikut:

| No | Parameter Keberhasilan (KPI) | Target Kinerja (6 Bulan Pasca-Rilis) | Metode Pengukuran |
|---|---|---|---|
| 1 | **Total Pengunduh (Downloads)** | Minimal 30.000 unduhan terpasang di Android & iOS | Dasbor Konsol Google Play & Apple App Store |
| 2 | **Pengguna Aktif Bulanan (MAU)** | Minimal 10.000 *Monthly Active Users* | Firebase Analytics & Log Keycloak Sesi |
| 3 | **Waktu Proses Verifikasi KYC** | Rata-rata < 24 jam kerja sejak berkas dikirim | Laporan audit timestamp `micro-joss-daftar` |
| 4 | **Layanan Terintegrasi SSO** | Minimal 5 hingga 8 layanan prioritas OPD telah terhubung SSO Bypass | Katalog aktif di aplikasi dan pengujian uji fungsi |
| 5 | **Kepuasan Pengguna (Rating)** | Rata-rata rating aplikasi $\ge 4.0$ dari skala 5.0 | Halaman ulasan publik toko aplikasi |
| 6 | **Tingkat Keberhasilan Notifikasi** | $\ge 98\%$ pesan terkirim sukses ke perangkat terdaftar | Firebase Cloud Messaging Delivery Console |
| 7 | **Tingkat Kelulusan ToT Internal** | 100% peserta programmer Diskominfo lulus uji praktik mandiri | Laporan Berita Acara Uji Kompetensi ToT |

---

## 24. KESIMPULAN DAN REKOMENDASI

### 24.1. Kesimpulan Eksekutif
Aplikasi **JOSS Mobile (Fase 2)** merupakan batu loncatan fundamental bagi transformasi digital Pemerintah Kabupaten Jombang. Dengan menggabungkan teknologi mobile mutakhir (*Clean Architecture* Flutter), standar autentikasi terpusat (Keycloak SSO OAuth 2.0), mekanisme pendaftaran berjenjang dengan e-KYC digital, serta kemudahan *In-App WebView SSO Bypass*, aplikasi ini mampu menyelesaikan masalah fragmentasi akses yang selama ini dirasakan oleh masyarakat dan aparatur sipil negara. Dokumen BRD dan Blueprint ini memberikan kepastian rancang bangun yang komprehensif, terukur, dan patuh terhadap regulasi nasional maupun daerah.

### 24.2. Rekomendasi Taktis & Strategis
Guna memastikan keberhasilan peluncuran dan keberlanjutan sistem, direkomendasikan langkah-langkah tindak lanjut berikut:
1. **Penyelesaian Aspek Legalitas:** Segera mengesahkan Dokumen Kebijakan Privasi serta menerbitkan Surat Edaran Bupati tentang Integrasi Layanan Publik ke JOSS Mobile.
2. **Kesiapan Akun Publikasi Toko Aplikasi:** Bidang Aptika Diskominfo bersama PIC yang ditunjuk segera menyelesaikan verifikasi organisasi pada Google Play Console dan penyiapan *D-U-N-S Number* untuk Apple Developer Program.
3. **Pelaksanaan Uji Keamanan (ITSA):** Mengagendakan pengujian penetrasi keamanan bersama Jombangkab-CSIRT pada tahap akhir pasca-UAT sebelum peluncuran resmi.
4. **Strategi Peluncuran Bertahap:** Menjalankan skenario *Soft Launching* (uji coba terbatas pada kalangan internal ASN Pemkab) guna memvalidasi stabilitas server sebelum *Grand Launching* seremonial kepada seluruh masyarakat umum Kabupaten Jombang.

---

## 25. PENUTUP

Dokumen *Business Requirements Document* (BRD) dan Blueprint Proses Bisnis ini disusun sebagai pedoman resmi yang mengikat bagi seluruh pemangku kepentingan dalam proyek pengembangan JOSS Mobile (Fase 2). Segala modifikasi atau penambahan fungsionalitas di kemudian hari wajib mengacu pada tata cara *Change Request* yang terdokumentasi dalam lembar riwayat revisi.

Dengan disetujuinya dokumen ini, seluruh tahapan teknis selanjutnya—mencakup perancangan antarmuka (UI/UX di Figma), penulisan kode sumber Flutter, konfigurasi endpoint microservice, pelaksanaan UAT, hingga program alih pengetahuan—dapat dilaksanakan secara selaras, terarah, dan profesional demi terwujudnya pelayanan publik Kabupaten Jombang yang unggul, inklusif, dan berdaya saing.

---

**Jombang, 12 Oktober 2026**

### LEMBAR PENGESAHAN DOKUMEN

| Disusun Oleh, | Ditinjau & Disetujui Oleh, | Mengetahui, |
|:---:|:---:|:---:|
| <br><br><br><u>**Tim Analis Sistem & Pengembang**</u><br>Konsultan Pengembang JOSS Mobile | <br><br><br><u>**R. Witcaksono Setyo Putro**</u><br>Pejabat Pembuat Komitmen (PPK)<br>Kabid Aptika Diskominfo Kab. Jombang | <br><br><br><u>**Kepala Dinas Kominfo**</u><br>Dinas Komunikasi dan Informatika<br>Pemerintah Kabupaten Jombang |
