# Dokumen User Acceptance Testing (UAT)
## Aplikasi JOSS Mobile (Flutter: Android & iOS) - Fase 2

---

## I. Informasi Pengujian
| **Item**               | **Detail**                                                                 |
| ---------------------- | -------------------------------------------------------------------------- |
| **Nama Proyek**        | JOSS Mobile (Jombang One Stop Service)                                                        |
| **Klien**              | Pemerintah Kabupaten Jombang — Dinas Komunikasi dan Informatika            |
| **Tanggal Pengujian**  | ..................................................                         |
| **Lokasi Pengujian**   | ..................................................                         |
| **Versi Aplikasi**     | v1.0.0 (Release Candidate)                                                 |
| **Perangkat Test**     | ..................................................                         |
| **Penguji (Klien)**    | ..................................................                         |
| **Pendamping (Dev)**   | ..................................................                         |

---

## II. Petunjuk Pengisian
Berikan tanda centang (✓) pada kolom **Status** sesuai dengan hasil pengujian:
- **[ PASS ]** : Fitur berjalan dengan baik sesuai skenario.
- **[ FAIL ]** : Fitur mengalami error, bug, atau tidak sesuai skenario (tuliskan detail di kolom Catatan).
- **[ N/A ]**  : Tidak dapat diaplikasikan / dilewati.

---

## III. Checklist Skenario UAT

### 1. Modul Autentikasi & SSO Keycloak (OIDC + PKCE)
| No | Skenario Pengujian | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---:|:---|
| 1.1 | Buka aplikasi pertama kali (Fresh Install) | Menampilkan Splash Screen lalu halaman Onboarding/Login. | | |
| 1.2 | Klik tombol "Masuk" / "Login" | Diarahkan ke halaman login Keycloak (via Chrome Custom Tabs). | | |
| 1.3 | Login dengan kredensial valid (SSO) | Login berhasil, CCT tertutup, diarahkan ke halaman Dashboard Mobile. | | |
| 1.4 | Login dengan kredensial tidak valid | Menampilkan pesan error dari Keycloak "Username/password salah". | | |
| 1.5 | Klik tombol "Daftar disini" | Diarahkan ke form registrasi native 3 langkah (*Langkah 1/3: Buat akun SSO Jombang*). Detail pengujian lihat **Bagian 1A**. | | |
| 1.6 | Klik tautan "Lupa kata sandi?" | Diarahkan ke alur permohonan reset kata sandi via tautan email resmi Keycloak. Detail pengujian lihat **Bagian 1B**. | | |
| 1.7 | Fitur Auto-Login (Tutup & buka app) | Aplikasi langsung masuk ke Dashboard tanpa meminta login ulang (Sesi tersimpan). | | |
| 1.8 | Fitur Logout (Keluar) | Sesi dihapus (di app & Keycloak), kembali ke halaman Login awal. | | |

---

### 1A. Modul Registrasi Warga & e-KYC (3 Langkah — Native Flow)

**Pra-Kondisi & Data Uji (Test Data):**
- Perangkat Test (Android min. API 26 / iOS min. 13.0) dengan izin Kamera & Penyimpanan.
- NIK valid 16 digit yang **belum terdaftar** dan NIK yang **sudah terdaftar** (untuk uji duplikasi).
- Berkas KTP & Swafoto memegang KTP (`.jpg`/`.png`, ukuran < 5 MB), serta berkas oversize (> 5 MB) dan format non-gambar (`.pdf`/`.txt`) untuk uji negatif.
- Koneksi ke `micro-wilayah-administratif` dan `micro-joss-daftar` (`POST registrasi/submit`, `GET kyc/status`) aktif.

#### A. Navigasi Masuk ke Registrasi
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| REG-01 | Navigasi dari Login ke Registrasi | Pada halaman Login (*"Selamat Datang!"*), tap tautan **"Daftar disini"**. | Aplikasi membuka halaman **Langkah 1/3: Buat akun SSO Jombang** dengan progress bar terisi 1/3. | | |
| REG-02 | Tombol Batal pada Langkah 1/3 | Pada Langkah 1/3, tap tombol **"Batal"** (saat form kosong maupun terisi sebagian). | Kembali ke halaman Login tanpa membuat akun di server (atau menampilkan dialog konfirmasi batal jika form sudah terisi). | | |

#### B. Langkah 1/3 — Buat Akun SSO Jombang (Data Diri, Kontak & Sandi)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| REG-1.01 | Submit form kosong | Kosongkan seluruh field lalu tap **"Selanjutnya"**. | Navigasi tertahan di Langkah 1/3; setiap field wajib menampilkan pesan error validasi yang jelas. | | |
| REG-1.02 | Validasi NIK selain 16 digit | Isi NIK dengan 15 digit, coba ketik 17 digit atau huruf/simbol. | Input hanya menerima angka; sistem menolak NIK selain tepat **16 digit numerik** (`^[0-9]{16}$`) dengan pesan error spesifik. | | |
| REG-1.03 | Validasi NIK valid | Isi NIK dengan 16 digit numerik valid. | Field NIK valid tanpa pesan error. | | |
| REG-1.04 | Input Nama Lengkap | Isi Nama Lengkap sesuai KTP dan uji input kosong / hanya spasi. | Nama valid diterima; input kosong atau hanya spasi ditolak dengan pesan error. | | |
| REG-1.05 | Pemilihan Jenis Kelamin | Pilih radio button **Laki-laki** lalu pindah ke **Perempuan**. | Hanya satu pilihan aktif (*mutually exclusive*) dan state tersimpan benar. | | |
| REG-1.06 | Validasi Format Email | Uji format salah (`aan@`, `aan.gmail.com`) lalu format valid (`aan@gmail.com`). | Format tidak valid ditolak dengan pesan error; format valid diterima. | | |
| REG-1.07 | Validasi & Normalisasi No. WhatsApp | Uji: `< 10` digit, `> 15` digit, awalan bukan `08`/`+62` (`021...`), dan format valid `081234567890` / `+6281234567890`. | Nomor non-seluler / panjang di luar 10–15 digit ditolak; awalan `08` atau `+62` (10–15 digit) diterima dan dinormalisasi sesuai kontrak API `no_wa`. | | |
| REG-1.08 | Indikator Aturan Kata Sandi Real-Time | Ketik bertahap: `abc` → `Abcd1234` → `Abcd1234#`. | Indikator centang hijau berubah real-time per syarat: `8-12 karakter`, `Huruf besar, kecil & angka`, `1 karakter khusus (#?!&@)`. | | |
| REG-1.09 | Kata Sandi > 12 karakter | Ketik kata sandi 13+ karakter (`Abcd1234#5678`). | Ditolak/dibatasi konsisten sesuai aturan UI (`8-12 karakter`) dan kebijakan Realm Keycloak `jombangkab`. | | |
| REG-1.10 | Toggle Masking/Show Password | Tap ikon mata pada field **Kata Sandi** dan **Konfirmasi Kata Sandi**. | Teks sandi berganti antara tersembunyi (`••••••`) dan terlihat jelas secara independen per field. | | |
| REG-1.11 | Validasi Konfirmasi Kata Sandi | Isi Konfirmasi Kata Sandi berbeda dengan Kata Sandi lalu tap **"Selanjutnya"**. | Muncul pesan error *"Konfirmasi kata sandi tidak cocok"* dan pengguna tidak dapat lanjut ke Langkah 2/3. | | |
| REG-1.12 | Lolos ke Langkah 2/3 | Isi seluruh field Langkah 1/3 dengan data valid lalu tap **"Selanjutnya"**. | Berpindah ke **Langkah 2/3: Lengkapi alamat Anda** dengan progress bar terisi 2/3. | | |

#### C. Langkah 2/3 — Lengkapi Alamat Anda (Cascading Master Wilayah)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| REG-2.01 | Load Master Provinsi | Buka Langkah 2/3 dengan koneksi aktif. | Memanggil `GET /master/provinsi` dan menampilkan daftar provinsi di dropdown **Provinsi**. | | |
| REG-2.02 | Cascading Provinsi → Kabupaten/Kota | Pilih salah satu **Provinsi** (mis. Jawa Timur). | Memanggil `GET /master/kabupaten?prov_id=...`; dropdown **Kabupaten/Kota** memuat daftar kab/kota di provinsi tersebut. | | |
| REG-2.03 | Cascading Kabupaten → Kecamatan | Pilih **Kabupaten/Kota** (mis. Kabupaten Jombang). | Memanggil `GET /master/kecamatan?kab_id=...`; dropdown **Kecamatan** memuat daftar kecamatan di Kab. Jombang. | | |
| REG-2.04 | Cascading Kecamatan → Desa/Kelurahan | Pilih **Kecamatan** (mis. Jombang / Mojoagung). | Memanggil `GET /master/kelurahan?kec_id=...`; dropdown **Desa/Kelurahan** memuat daftar desa/kelurahan terkait. | | |
| REG-2.05 | Reset Cascading saat Parent Berubah | Setelah memilih lengkap hingga Desa/Kelurahan, ubah pilihan **Provinsi** atau **Kabupaten/Kota**. | Dropdown di bawahnya otomatis ter-reset kosong agar tidak terjadi data wilayah tidak sinkron. | | |
| REG-2.06 | Input RT, RW, dan Kode Pos | Isi **RT** (`002`), **RW** (`005`), dan **Kode POS** (`61411`). Uji huruf dan Kode Pos ≠ 5 digit. | Hanya menerima angka; nilai RT dan RW terpetakan ke field `rt` & `rw` dengan tepat (tidak tertukar); Kode Pos valid hanya 5 digit. | | |
| REG-2.07 | Input Alamat Detail & Validasi Kosong | Kosongkan Alamat Detail atau salah satu field wajib lalu tap **"Selanjutnya"**. | Navigasi tertahan dan menampilkan pesan error pada field yang belum diisi. | | |
| REG-2.08 | Tombol Kembali (Retensi Data) | Tap **"Kembali"** ke Langkah 1/3 lalu tap **"Selanjutnya"** lagi. | Seluruh data yang sudah diisi di Langkah 1/3 dan 2/3 tetap tersimpan (tidak reset). | | |
| REG-2.09 | Lolos ke Langkah 3/3 | Lengkapi semua field Langkah 2/3 lalu tap **"Selanjutnya"**. | Berpindah ke **Langkah 3/3: Lampirkan identitas Anda** dengan progress bar penuh 3/3. | | |

#### D. Langkah 3/3 — Lampirkan Identitas Anda (Dokumen e-KYC)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| REG-3.01 | State Awal Tombol Submit | Buka Langkah 3/3 saat belum ada file diunggah dan S&K belum dicentang. | Tombol **`Kirim Data Sekarang`** berada dalam state **disabled** / tidak dapat mengirim data. | | |
| REG-3.02 | Izin Kamera / Penyimpanan | Tap **"Unggah"** saat izin kamera belum diberikan; uji tolak izin lalu izinkan. | Penolakan izin menampilkan dialog informatif ke Pengaturan (tidak crash); saat diizinkan kamera/galeri terbuka normal. | | |
| REG-3.03 | Pengambilan / Unggah Foto KTP | Tap **"Unggah"** pada **Foto KTP**, ambil foto KTP asli yang jelas. | Layar kamera menampilkan panduan bingkai KTP; setelah capture, tampil preview thumbnail, nama file, ukuran file, dan tombol **"Ganti file"**. | | |
| REG-3.04 | Pengambilan / Unggah Swafoto dengan KTP | Tap **"Unggah"** pada **Swafoto dengan KTP**, ambil swafoto wajah memegang KTP. | Kamera depan terbuka dengan panduan wajah & KTP; setelah diambil, tampil preview file, ukuran file, dan tombol **"Ganti file"**. | | |
| REG-3.05 | Fitur "Ganti file" | Pada berkas KTP atau Swafoto yang sudah diunggah, tap **"Ganti file"** lalu pilih gambar baru. | Preview, nama file, dan ukuran file diperbarui dengan berkas baru tanpa error. | | |
| REG-3.06 | Validasi Ukuran File > 5 MB | Uji unggah foto > 5 MB atau uji kompresi otomatis. | Sistem mengompres otomatis sesuai batas upload, atau menolak berkas > 5 MB dengan pesan error yang jelas. | | |
| REG-3.07 | Validasi Format File Tidak Didukung | Uji unggah file non-gambar (mis. `.pdf` / `.txt`). | Sistem menolak file dan menampilkan pesan bahwa hanya format `.jpg`, `.jpeg`, atau `.png` yang didukung. | | |
| REG-3.08 | Submit Parsial (Hanya 1 Berkas) | Unggah hanya Swafoto (Foto KTP kosong) atau hanya Foto KTP, lalu coba submit. | Tombol submit tetap **disabled** atau menampilkan pesan agar melengkapi kedua dokumen (Foto KTP & Swafoto). | | |
| REG-3.09 | Akses Tautan Syarat & Ketentuan / Kebijakan Privasi | Tap tautan **"Syarat & Ketentuan"** dan **"Kebijakan Privasi"**. | Membuka dokumen resmi via webview; saat kembali ke Langkah 3/3, berkas yang sudah diunggah tidak hilang. | | |
| REG-3.10 | Validasi Checkbox Persetujuan | Kedua foto sudah diunggah, tetapi checkbox S&K **belum dicentang**. | Tombol **`Kirim Data Sekarang`** tetap **disabled** / gagal submit dengan peringatan wajib menyetujui S&K & Kebijakan Privasi. | | |
| REG-3.11 | Tombol Kembali dari Langkah 3/3 | Tap **"Kembali"** ke Langkah 2/3, lalu tap **"Selanjutnya"** kembali ke Langkah 3/3. | Berkas KTP, Swafoto, dan status checkbox di Langkah 3/3 tetap terjaga. | | |
| REG-3.12 | Aktivasi Tombol Submit Penuh | Foto KTP terunggah + Swafoto terunggah + Checkbox S&K dicentang. | Tombol **`Kirim Data Sekarang`** berubah aktif dan siap ditekan. | | |

#### E. Pengiriman Data (`POST /registrasi/submit`) & Konfirmasi Akhir
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| REG-4.01 | Submit Registrasi Berhasil (`200 OK`) | Tap **`Kirim Data Sekarang`** dengan seluruh data & berkas valid. | Muncul indikator loading; request `POST /micro-joss-daftar/registrasi/submit` (`multipart/form-data`) sukses; beralih ke layar **"Selamat, Akunmu Sedang Diverifikasi"**. | | |
| REG-4.02 | Verifikasi Payload di Backend / Keycloak | Periksa record di database `micro-joss-daftar` & Keycloak Admin. | Seluruh field (`nik`, `nama`, `email`, `no_wa`, `jenis_kelamin`, `provinsi`, `kabupaten`, `kecamatan`, `kelurahan`, `alamat`, `rt`, `rw`, `kode_pos`, `ktp`, `selfie`) tersimpan lengkap dan akun terbentuk dengan status pending KYC. | | |
| REG-4.03 | Cegah Double Submit | Tap **`Kirim Data Sekarang`** berulang kali secara cepat saat loading. | Aplikasi hanya mengirim **1 kali** request ke server. | | |
| REG-4.04 | Penanganan NIK / Email Duplikat (`400`/`409`) | Daftar memakai **NIK** atau **Email** yang sudah terdaftar di Keycloak. | Menampilkan pesan error spesifik (mis. *"NIK/Email sudah terdaftar"*) tanpa menghapus isian form yang sudah ada. | | |
| REG-4.05 | Tombol "Selesai" pada Layar Konfirmasi | Pada layar *"Selamat, Akunmu Sedang Diverifikasi"*, tap **"Selesai"**. | Pengguna diarahkan ke layar tujuan yang disepakati (Halaman Login atau Beranda). | | |

#### F. Pasca-Registrasi, Status KYC & Pembatasan Akses
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| REG-5.01 | Login dengan Akun Baru (Pending KYC) | Login menggunakan NIK/email dan kata sandi akun yang baru didaftarkan. | Login SSO Keycloak berhasil; sistem memanggil `GET /kyc/status` dan menampilkan status **"Menunggu Verifikasi"**. | | |
| REG-5.02 | Pembatasan Akses Layanan Khusus | Dalam status *Menunggu Verifikasi*, akses layanan wajib KYC terverifikasi. | Muncul alert bahwa akun masih dalam antrean verifikasi dan transaksi khusus dibatasi, sementara katalog informasi umum tetap dapat diakses. | | |
| REG-5.03 | Approval KYC oleh Admin (`VERIFIED`) | Admin menyetujui berkas di backoffice, lalu user refresh/buka aplikasi. | User menerima push notification persetujuan; status berubah menjadi **Terverifikasi** dan layanan penuh + SSO bypass terbuka. | | |
| REG-5.04 | Penolakan KYC oleh Admin (`REJECTED`) | Admin menolak berkas dengan catatan alasan penolakan. | User menerima notifikasi dan melihat status **Ditolak** beserta catatan alasan serta opsi unggah ulang berkas. | | |

#### G. Ketahanan Jaringan & Edge Cases
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| REG-6.01 | Gagal Load Wilayah (Offline) | Matikan internet saat masuk ke Langkah 2/3. | Muncul pesan error ramah dan tombol **"Coba Lagi"** (retry `GET /master/provinsi`), tidak *force close*. | | |
| REG-6.02 | Koneksi Terputus saat Submit | Matikan internet tepat saat menekan **`Kirim Data Sekarang`**. | Muncul pesan gagal koneksi/timeout; data form dan foto KTP/swafoto tetap tersimpan agar user dapat mengirim ulang. | | |
| REG-6.03 | Keyboard Overlap pada Form Panjang | Tap field terbawah pada Langkah 1/3 & 2/3 di layar kecil (≤ 5.5 inci). | Layar otomatis scroll sehingga field aktif dan tombol aksi tidak tertutup keyboard virtual. | | |
| REG-6.04 | Tombol Back Fisik / Gesture OS | Tekan tombol Back Android / swipe back iOS dari Langkah 2/3 atau 3/3. | Kembali ke langkah sebelumnya dengan mempertahankan data, bukan langsung keluar dari proses registrasi. | | |

---

### 1B. Modul Lupa & Reset Kata Sandi (Tautan Email Resmi Keycloak)

**Pra-Kondisi & Data Uji (Test Data):**
- Akun uji aktif di Keycloak Realm `jombangkab` dengan alamat email valid yang inbox-nya dapat diakses oleh penguji.
- Konfigurasi SMTP pada server Keycloak (`sso-v2.jombangkab.go.id`) aktif untuk pengiriman email reset password.
- Kebijakan kompleksitas kata sandi (*Password Policy*) dan batas kedaluwarsa tautan (*Action Token Lifespan*) pada Realm `jombangkab` sudah terkonfigurasi.

| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| RST-01 | Akses Fitur "Lupa kata sandi?" dari Login | Pada halaman Login (*"Selamat Datang!"*), tap tautan **`Lupa kata sandi?`**. | Membuka halaman permohonan **Reset Kata Sandi** (atau mengarahkan ke halaman *Forgot Password* resmi Keycloak via browser/Chrome Custom Tabs) dengan tombol kembali yang jelas. | | |
| RST-02 | Validasi Input Email Kosong / Format Salah | Kosongkan kolom email atau isi format email tidak valid (mis. `user@`), lalu tap **`Reset Password`** / Submit. | Pengajuan tertahan dan muncul pesan validasi agar memasukkan alamat email yang valid. | | |
| RST-03 | Permohonan Reset dengan Email Terdaftar | Masukkan email akun yang terdaftar di Keycloak, lalu tap **`Reset Password`** / Submit. | Aplikasi menampilkan layar/pesan konfirmasi **"Periksa email Anda"** (instruksi memeriksa kotak masuk atau folder spam untuk klik tautan reset), dan email berisi tautan resmi Keycloak masuk ke inbox pengguna. | | |
| RST-04 | Permohonan Reset dengan Email Tidak Terdaftar | Masukkan alamat email yang belum terdaftar di ekosistem JOSS, lalu submit. | Sistem menangani request dengan aman tanpa crash dan tanpa membocorkan informasi sensitif akun (*anti-user enumeration* sesuai kebijakan keamanan Keycloak). | | |
| RST-05 | Validasi Password Lemah / Tidak Cocok di Halaman Tautan | Buka tautan reset dari email, masukkan kata sandi baru yang tidak memenuhi kebijakan Realm `jombangkab` atau konfirmasi berbeda, lalu simpan. | Halaman reset Keycloak menolak dan menampilkan pesan aturan kata sandi yang harus dipenuhi. | | |
| RST-06 | Penggantian Kata Sandi Berhasil via Tautan Email | Buka tautan reset dari email, isi kata sandi baru & konfirmasi yang valid sesuai kebijakan Keycloak, lalu simpan. | Muncul konfirmasi bahwa kata sandi berhasil diperbarui dan pengguna dapat kembali ke aplikasi JOSS Mobile. | | |
| RST-07 | Tautan Reset Kedaluwarsa / Sudah Terpakai (*Single-Use*) | Klik ulang tautan reset yang sudah pernah digunakan atau sudah melewati batas waktu kedaluwarsa Keycloak. | Tautan ditolak dengan pesan *"Tautan sudah kedaluwarsa / tidak valid"*, sehingga pengguna tidak bisa mengubah password ulang dengan link lama. | | |
| RST-08 | Login Ulang Memakai Kata Sandi Baru vs Lama | Kembali ke Login JOSS Mobile: (1) coba login memakai kata sandi **lama**, lalu (2) login memakai kata sandi **baru**. | Login dengan kata sandi **lama** ditolak (`401`); login dengan kata sandi **baru** berhasil masuk ke halaman Beranda. | | |
| RST-09 | Penanganan Kondisi Offline Saat Mengajukan Reset | Matikan koneksi internet lalu tap **`Reset Password`** / akses halaman reset. | Muncul pesan gagal koneksi yang ramah tanpa *force close*. | | |

---

### 2. Modul Keamanan & Token Management
| No | Skenario Pengujian | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---:|:---|
| 2.1 | Validasi Expired Token | Saat token habis, mekanisme *Refresh Token* berjalan otomatis tanpa *force logout*. | | |

### 3. Modul Dashboard & Navigasi Utama
| No | Skenario Pengujian | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---:|:---|
| 3.1 | Tampilan Dashboard | Menampilkan UI sesuai desain (Nama user, foto profil, kategori layanan). | | |
| 3.2 | Navigasi Bottom Bar | Berpindah dengan lancar antara tab (Beranda, Riwayat, Notifikasi, Profil). | | |
| 3.3 | Banner/Slider Pengumuman | Slider informasi di beranda dapat digeser (swipe) dan diklik. | | |

### 4. Modul Katalog Layanan & Pencarian
| No | Skenario Pengujian | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---:|:---|
| 4.1 | Filter Layanan per Kategori | Menampilkan list layanan sesuai kategori (Kepegawaian, Ketenagakerjaan, dll). | | |
| 4.2 | Fitur Pencarian Layanan (Search Bar) | Mengetik nama layanan menampilkan hasil pencarian yang relevan & cepat. | | |
| 4.3 | Klik detail layanan publik | Menampilkan deskripsi layanan, syarat, dan tombol aksi (Akses Layanan). | | |
| 4.4 | Akses Layanan Web (Integrasi SSO) | Saat klik layanan pihak ketiga (misal: MKJU), diarahkan via Chrome Custom Tab otomatis login tanpa input password lagi. | | |

### 5. Modul Profil, Verifikasi KYC & Pengaturan Aplikasi

**Pra-Kondisi & Data Uji (Test Data):**
- Tersedia akun uji dengan berbagai status KYC (`Belum Terverifikasi`, `Menunggu Verifikasi`, `Terverifikasi`, `Ditolak`) serta akun ASN/Non-ASN vs Warga Umum.
- Endpoint `GET /micro-joss-profile/profile`, `GET /micro-joss-daftar/kyc/status`, dan `POST /openid-connect/logout` aktif.
- Tautan resmi **Kebijakan Privasi**, **Syarat & Ketentuan**, serta portal `helpdesk.jombangkab.go.id` / nomor **WhatsApp Center Diskominfo Jombang** tersedia.

#### A. Kartu Profil, Data Akun, Foto Profil & Status KYC
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PRF-01 | Tampilan Halaman Profil Pengguna | Tap tab **`Profile`** pada Bottom Navigation Bar. | Tab **`Profile`** berubah menjadi aktif; kartu atas menampilkan Foto Profil, Nama Lengkap, Email, Nomor HP (`+62...`), serta versi aplikasi aktual (bukan angka dummy `8.0.0`). | | |
| PRF-02 | Halaman "Data Akun" | Tap menu **`Data Akun`** (*"Informasi data pribadi Anda"*). | Menampilkan data lengkap dari `GET /profile` (NIK, Nama, Jenis Kelamin, Email, No. WhatsApp, Alamat Domisili, serta NIP/OPD/Jabatan khusus bagi Pegawai/ASN). | | |
| PRF-03 | Akses "Kode QR Digital" (Jika Diaktifkan) | Tap tombol **`Kode QR Digital`** di kanan bawah kartu profil. | Menampilkan QR Code identitas digital akun JOSS yang valid (atau disembunyikan jika belum masuk scope rilis Fase 2). | | |
| PRF-04 | Status Verifikasi KYC Akun | Cek status KYC pada akun dengan status berbeda: *Belum Terverifikasi*, *Menunggu Verifikasi*, *Terverifikasi*, dan *Ditolak*. | Lencana/halaman status menampilkan status sesuai `GET /kyc/status`; untuk status *Ditolak* menampilkan alasan penolakan dan opsi unggah ulang berkas. | | |
| PRF-05 | Peringatan Akun Belum Terverifikasi | Gunakan akun belum terverifikasi lalu coba akses layanan publik khusus wajib KYC. | Muncul alert/modal peringatan bahwa akun belum terverifikasi dan mengarahkan ke proses/status KYC. | | |
| PRF-06 | Edit Foto Profil | Buka ubah foto profil, pilih foto dari Galeri/Kamera yang valid (`.jpg`/`.png`). | Foto berhasil diunggah ke server dan langsung terupdate pada kartu **Profile** maupun header **Home**. | | |

#### B. Pengaturan Aplikasi & Kebersihan Konten UI
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PRF-1.01 | Verifikasi Bebas Teks Placeholder / Template | Periksa seluruh label & subjudul di menu **Pengaturan Aplikasi** dan **Lainnya**. | Tidak ada teks *Lorem ipsum* pada menu **`Notifikasi`** & **`Voice Command`**, serta tidak ada teks sisa template *"Jogja Smart Service"* pada **`Tentang JOSS`**. | | |
| PRF-1.02 | Menu Pengaturan "Notifikasi" | Tap menu **`Notifikasi`** di bagian **Pengaturan Aplikasi**. | Membuka halaman preferensi notifikasi (toggle aktif/nonaktif notifikasi lokal/push) dan menyimpan preferensi dengan benar. | | |
| PRF-1.03 | Penyesuaian Scope Menu "Tema", "Presensi Pegawai" & "Voice Command" | Periksa menu **`Tema`**, **`Presensi Pegawai`**, dan **`Voice Command`** untuk akun Warga vs Pegawai. | Menu yang tidak masuk scope rilis (mis. multi-tema karena disepakati Light Mode atau Voice Command) disembunyikan/berfungsi penuh; **`Presensi Pegawai`** hanya tampil bagi akun Pegawai, bukan Warga Umum. | | |

#### C. Bantuan & Laporan, Tentang JOSS & Keluar Akun (Logout)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PRF-2.01 | Menu "Bantuan & Laporan" (Helpdesk / WhatsApp) | Tap menu **`Bantuan & Laporan`** (*"Chat dengan customer service kami"*). | Membuka kanal Helpdesk resmi Pemkab Jombang (**WhatsApp Center Diskominfo** dengan template pesan otomatis atau WebView `helpdesk.jombangkab.go.id`) tanpa error. | | |
| PRF-2.02 | Menu "Tentang JOSS" & Dokumen Legal | Tap menu **`Tentang JOSS`** dan periksa informasi di dalamnya (termasuk Kebijakan Privasi & Syarat Ketentuan). | Menampilkan deskripsi resmi **JOSS (Jombang One Stop Service)** Kabupaten Jombang, versi aplikasi yang benar, serta tautan Kebijakan Privasi & S&K yang dapat dibuka via WebView. | | |
| PRF-2.03 | Konfirmasi "Keluar Akun" (Batal vs Ya) | Tap tombol **`Keluar Akun`** di bagian bawah halaman Profile. | Muncul pop-up dialog konfirmasi logout (`Batal` / `Ya, Keluar`); jika tap `Batal`, sesi tetap aktif di halaman Profile. | | |
| PRF-2.04 | Eksekusi Logout Penuh & Keamanan Sesi | Pada dialog konfirmasi logout, tap **`Ya, Keluar`**. | Memanggil `POST /openid-connect/logout`, menghapus token di `flutter_secure_storage`, memutus relasi `fcm_token`, lalu mengarahkan ke halaman Login; menutup & membuka ulang app tetap berada di halaman Login. | | |

#### D. Ketahanan Jaringan Modul Profil & Pengaturan
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PRF-3.01 | Buka Halaman Profile Saat Offline | Matikan internet lalu tap tab **`Profile`** dan **`Data Akun`**. | Data profil terakhir dari cache tetap tampil rapi; jika melakukan aksi yang butuh internet (mis. edit foto/buka helpdesk web), tampil pesan error koneksi ramah tanpa *force close*. | | |

### 6. Modul Push Notifikasi (Firebase FCM) & Pusat Notifikasi

**Pra-Kondisi & Data Uji (Test Data):**
- Konfigurasi Firebase Cloud Messaging (FCM) aktif di Android & iOS beserta channel prioritas tinggi (`high_importance_channel`) pada `flutter_local_notifications`.
- Tersedia backend/Firebase Console pengirim untuk uji 2 mode notifikasi:
  1. **Broadcast / Grup (Topic):** mis. `all_users` / `pengumuman_daerah` (untuk info JDIH, Berita, Pengumuman Pemkab).
  2. **Personal / Targeted (User ID / NIP):** dikirim ke `device_fcm_token` akun tertentu (mis. info KYC, SIM Pelayanan, Presensi, Talenta).
- Tersedia payload uji dengan tautan aksi dokumen (`Bukti Pengambilan`, `Unduh PDF`, `Lihat Berkas`) dan payload deep-link.

#### A. Izin Notifikasi & Sinkronisasi Token FCM
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| NTF-01 | Izin Notifikasi Saat Pertama Kali Buka/Login | Buka aplikasi di Android 13+ / iOS saat dialog izin notifikasi muncul, lalu pilih **Izinkan (Allow)**. | Izin notifikasi diberikan; aplikasi memperoleh `device_fcm_token` valid dari Firebase Messaging. | | |
| NTF-02 | Penanganan Jika Izin Notifikasi Ditolak | Tolak (*Don't Allow*) izin notifikasi pada dialog sistem. | Aplikasi tetap berjalan normal tanpa crash, tidak memunculkan dialog berulang yang mengganggu, dan fitur daftar riwayat notifikasi di dalam aplikasi tetap dapat dibuka. | | |
| NTF-03 | Registrasi Token FCM Saat Login & Unlink Saat Logout | Login sebagai akun **User A**, cek token di backend; lalu Logout dan login sebagai **User B** di HP yang sama. | Saat login, `fcm_token` terikat ke User A; saat logout, relasi token User A dicabut/di-unlink sehingga notifikasi personal User A tidak masuk ke sesi User B. | | |

#### B. Penerimaan Push Notification (Dual-Mode & 3 State Aplikasi)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| NTF-1.01 | Terima Push Notification — App Tertutup (*Terminated*) | Tutup penuh (*kill/swipe*) aplikasi, lalu kirim pesan FCM ke perangkat uji. | Muncul pop-up notifikasi di *System Tray* / bar notifikasi Android & iOS lengkap dengan judul dan isi pesan. | | |
| NTF-1.02 | Terima Push Notification — App di Latar Belakang (*Background*) | Minimize aplikasi (*Home button*), lalu kirim pesan FCM. | Muncul notifikasi di *System Tray* perangkat dengan suara/getar standar OS. | | |
| NTF-1.03 | Terima Push Notification — App Terbuka (*Foreground*) | Biarkan aplikasi terbuka di layar depan, lalu kirim pesan FCM. | Aplikasi menangkap event `onMessage`, menampilkan *Heads-Up Banner* lokal (`high_importance_channel`), dan memperbarui indikator lonceng notifikasi. | | |
| NTF-1.04 | Uji Mode Broadcast / Grup (Topic) | Kirim notifikasi broadcast ke topic publik (mis. pengumuman JDIH / info daerah). | Seluruh perangkat uji yang terdaftar pada topic menerima notifikasi secara serentak. | | |
| NTF-1.05 | Uji Mode Personal / Targeted (Per Akun) | Kirim notifikasi personal hanya ke User A (mis. status KTP-el / Presensi / Talenta) saat HP lain login sebagai User B. | Hanya perangkat milik **User A** yang menerima notifikasi; perangkat **User B** tidak menerima notifikasi tersebut. | | |

#### C. Tampilan Pusat Notifikasi, Pengelompokan & Badge Unread
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| NTF-2.01 | Indikator Badge pada Ikon Lonceng Beranda | Terima 1 notifikasi baru lalu periksa ikon lonceng di pojok kanan atas **Home**. | Muncul indikator dot/badge hijau pada ikon lonceng menandakan ada notifikasi belum dibaca. | | |
| NTF-2.02 | Tampilan Daftar & Pengelompokan Tanggal | Tap ikon lonceng untuk membuka halaman **Notifikasi**. | Halaman **Notifikasi** tampil rapi dengan pengelompokan tanggal (mis. **`HARI INI • ...`**, **`KEMARIN • ...`**), label sumber layanan (`SIM Pelayanan`, `E-Presensi ASN Terpadu`, `Talenta`, `JDIH`), judul, isi ringkas, dan timestamp. | | |
| NTF-2.03 | Pembaruan Status Dibaca (*Mark as Read*) | Buka halaman **Notifikasi** atau tap kartu notifikasi yang belum dibaca, lalu kembali ke **Home**. | Status item tercatat sudah dibaca dan badge/dot hijau pada ikon lonceng berkurang atau hilang jika semua sudah terbaca. | | |
| NTF-2.04 | Empty State Pusat Notifikasi | Buka halaman **Notifikasi** pada akun baru yang belum pernah menerima notifikasi. | Menampilkan ilustrasi/pesan *Empty State* ramah (mis. *"Belum ada notifikasi saat ini"*), bukan layar kosong/error. | | |

#### D. Interaksi Deep-Link & Tombol Aksi pada Kartu Notifikasi
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| NTF-3.01 | Tap Notifikasi dari System Tray (*Deep-Link*) | Tap banner notifikasi FCM saat app di *background* atau *terminated*. | Aplikasi terbuka dan langsung mengarah ke halaman **Notifikasi** atau modul tujuan yang sesuai payload `deeplink` (mis. Berita / Detail Aktivitas / Layanan). | | |
| NTF-3.02 | Tombol Aksi Unduh (`Bukti Pengambilan` / `Unduh PDF`) | Pada kartu notifikasi yang memiliki tombol **`Bukti Pengambilan`** atau **`Unduh PDF (1.2 MB)`**, tap tombol tersebut. | Aplikasi mengunduh berkas PDF secara aman dan membuka preview/dialog simpan PDF tanpa error perizinan penyimpanan. | | |
| NTF-3.03 | Tombol Aksi `Lihat Berkas` | Tap tombol **`Lihat Berkas`** pada kartu notifikasi (`SIM Pelayanan` / `Talenta`). | Membuka halaman detail berkas atau In-App WebView SSO menuju dokumen/layanan terkait tanpa perlu login ulang. | | |
| NTF-3.04 | Penanganan Tautan / Berkas Aksi Error (`404`) | Simulasikan URL PDF/berkas pada tombol aksi notifikasi rusak atau tidak ditemukan. | Menampilkan pesan error yang ramah (mis. *"Berkas gagal dimuat, silakan coba lagi"*), aplikasi tidak crash. | | |

#### E. Riwayat Layanan, Offline Cache & Ketahanan Jaringan
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| NTF-4.01 | Pull-to-Refresh & Urutan Kronologis | Tarik layar ke bawah pada halaman **Notifikasi**. | Daftar notifikasi diperbarui dari server/storage dan tetap terurut dari waktu terbaru ke terlama. | | |
| NTF-4.02 | Buka Notifikasi Saat Offline | Matikan koneksi internet lalu buka halaman **Notifikasi**. | Riwayat notifikasi yang sudah pernah diterima tetap tampil dari cache lokal (atau tampil pesan offline ramah jika belum ada cache) tanpa *force close*. | | |
| NTF-4.03 | Halaman Riwayat Akses Layanan | Cek riwayat layanan yang terakhir diakses pengguna (jika terpisah/tercatat di aplikasi). | Menampilkan daftar log layanan yang terakhir diakses oleh user dengan akurat. | | |

### 7. Pengujian Lingkungan Offline / Error Handling
| No | Skenario Pengujian | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---:|:---|
| 7.1 | Buka aplikasi tanpa koneksi internet | Menampilkan pesan "Tidak ada koneksi internet". Data terakhir (cache) tetap tampil. | | |
| 7.2 | Akses layanan saat server maintenance | Menampilkan *Error State / Empty State* yang ramah pengguna (bukan force close). | | |

---

### 8. Modul Berita Daerah ("Kabar Jombang")

**Pra-Kondisi & Data Uji (Test Data):**
- Endpoint REST API Berita resmi dari portal `jombangkab.go.id` (atau fallback `/wp-json/wp/v2/posts?_embed`) aktif dan mengembalikan daftar berita lintas kategori (mis. *Kabupaten*, *Pariwisata*, *Pemuda*, *Penghargaan*).
- Tersedia minimal 10+ artikel berita pada rentang tanggal berbeda, termasuk artikel ber-gambar dan artikel uji dengan thumbnail URL rusak/kosong.
- Perangkat terhubung ke internet (untuk skenario normal) dan mendukung mode offline (untuk skenario error/cache).

#### A. Widget "Kabar Jombang Hari Ini" di Beranda (`Home`)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| BRT-01 | Tampilan Kartu Berita Beranda | Buka halaman **Home** dan scroll ke bagian **Kabar Jombang Hari Ini**. | Menampilkan daftar kartu berita horizontal (*carousel*) dengan thumbnail, badge kategori, tanggal terbit, judul berita (elipsis rapi jika panjang), dan estimasi waktu baca (`... mnt baca`). | | |
| BRT-02 | Scroll Horizontal Kartu Berita | Geser (*swipe*) deretan kartu berita ke kiri dan kanan. | Pergeseran kartu berjalan mulus tanpa *lag* atau terpotong layout-nya. | | |
| BRT-03 | Aksi Klik Kartu Berita di Beranda | Tap salah satu kartu berita di bagian **Kabar Jombang Hari Ini**. | Langsung membuka halaman **Detail Berita** untuk artikel yang dipilih. | | |
| BRT-04 | Tautan "Lihat Semua" | Tap teks **"Lihat Semua"** di kanan judul **Kabar Jombang Hari Ini**. | Mengarahkan pengguna ke halaman daftar berita lengkap **Kabar Jombang**. | | |

#### B. Halaman Daftar Berita ("Kabar Jombang")
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| BRT-1.01 | Load Daftar Berita Awal | Buka halaman **Kabar Jombang** dengan koneksi aktif. | Menampilkan loading shimmer/indikator singkat lalu daftar berita terbaru dari `jombangkab.go.id` lengkap dengan thumbnail, badge kategori, judul, cuplikan teks (*excerpt*), dan hari/tanggal terbit. | | |
| BRT-1.02 | Validasi Konten & Bebas Teks Placeholder | Periksa header dan setiap item daftar berita di UI. | Tidak ada teks *Lorem ipsum*, tidak ada tag HTML mentah (`<p>`, `<br>`, `&amp;`), dan penulisan judul/tanggal terformat rapi. | | |
| BRT-1.03 | Pagination / Muat Berita Berikutnya | Scroll daftar berita hingga bagian paling bawah. | Memuat halaman berita berikutnya secara otomatis (*infinite scroll* / tombol muat lagi) tanpa duplikasi artikel atau *freeze*. | | |
| BRT-1.04 | Pull-to-Refresh | Tarik layar ke bawah (*swipe down*) pada daftar berita. | Memanggil ulang API berita dan memperbarui daftar dengan artikel terbaru. | | |
| BRT-1.05 | Penanganan Thumbnail Kosong / Gagal Muat | Tampilkan berita yang tidak memiliki gambar atau URL gambar error (`404`). | Menampilkan gambar fallback/placeholder resmi yang rapi (tidak menampilkan icon gambar pecah/error merah Flutter). | | |
| BRT-1.06 | Tombol Kembali (`<`) | Tap tombol back melingkar di kiri atas halaman **Kabar Jombang**. | Kembali ke halaman **Home** dengan lancar. | | |

#### C. Pencarian & Filter Berita
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| BRT-2.01 | Pencarian Kata Kunci Valid | Ketik kata kunci (mis. `"Batik"` atau `"Wonosalam"`) pada kolom **`Cari berita disini..`**. | Daftar berita terfilter (dengan *debounce*) menampilkan hanya artikel yang relevan dengan kata kunci. | | |
| BRT-2.02 | Pencarian Tidak Ditemukan (Empty State) | Ketik kata kunci acak yang tidak ada di database berita (mis. `"xyz123abc"`). | Menampilkan tampilan *Empty State* yang ramah (mis. *"Berita tidak ditemukan"*) dan opsi hapus pencarian. | | |
| BRT-2.03 | Pencarian Suara (Ikon Mikrofon) | Tap ikon mikrofon pada kolom pencarian (jika fitur diaktifkan). | Meminta izin mikrofon dan mengonversi ucapan menjadi teks pencarian; jika fitur *Voice Command* belum masuk scope rilis, pastikan ikon tidak memicu crash / dihapus dari UI. | | |
| BRT-2.04 | Filter Berdasarkan "Jenis Berita" | Tap chip **`Jenis Berita v`** lalu pilih kategori tertentu (mis. *Pariwisata* atau *Penghargaan*). | Daftar berita hanya menampilkan artikel pada kategori terpilih dan chip menampilkan status filter aktif. | | |
| BRT-2.05 | Buka & Tutup Bottom Sheet "Pilih tanggal berita" | Tap chip **`Tanggal v`**, lalu tap **`Batal`** (atau tap area gelap di luar sheet). | Bottom sheet **`Pilih tanggal berita`** muncul dengan field **`Tanggal mulai`** & **`Tanggal akhir`**; saat dibatalkan sheet tertutup tanpa mengubah filter aktif. | | |
| BRT-2.06 | Filter Rentang Tanggal Valid | Pada sheet **`Pilih tanggal berita`**, pilih **`Tanggal mulai`** (mis. `10 Okt 2026`) dan **`Tanggal akhir`** (mis. `10 Nov 2026`), lalu tap **`Simpan`**. | Sheet tertutup dan daftar berita terfilter hanya pada rentang tanggal yang dipilih. | | |
| BRT-2.07 | Validasi Rentang Tanggal Terbalik | Pilih **`Tanggal mulai`** lebih besar dari **`Tanggal akhir`** lalu tap **`Simpan`**. | Sistem menolak input atau menampilkan pesan peringatan *"Tanggal mulai tidak boleh melebihi tanggal akhir"*. | | |
| BRT-2.08 | Kombinasi Filter (Search + Jenis Berita + Tanggal) | Aktifkan kata kunci pencarian, kategori **Kabupaten**, dan rentang tanggal sekaligus. | Hasil daftar berita memenuhi ketiga kriteria filter secara bersamaan (operator AND) dengan akurat. | | |
| BRT-2.09 | Reset Filter Aktif | Setelah menerapkan filter kategori/tanggal, lakukan reset atau pilih "Semua". | Daftar berita kembali menampilkan seluruh berita terbaru tanpa harus menutup halaman. | | |

#### D. Halaman Detail Berita
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| BRT-3.01 | Tampilan Header & Metadata Detail Berita | Buka salah satu artikel berita dari Beranda atau Daftar Berita. | Menampilkan foto header full-width, tombol back (`<`), badge kategori, judul lengkap berita, tanggal terbit, dan identitas penulis/sumber (mis. **`Ditulis oleh Pemkab Jombang`**). | | |
| BRT-3.02 | Rendering Isi Artikel & Kotak Ringkasan | Baca isi artikel dari paragraf ringkasan (box atas) hingga akhir artikel. | Konten artikel tampil lengkap, mudah dibaca, bebas tag HTML mentah, dan **tidak terjadi duplikasi paragraf berulang** antara kotak ringkasan dengan isi berita. | | |
| BRT-3.03 | Scroll Artikel Panjang & Media Tambahan | Scroll artikel berita yang panjang hingga bagian paling bawah. | Seluruh isi berita (termasuk foto tambahan/subjudul/kutipan jika ada) dapat di-scroll lancar tanpa teks terpotong di tepi layar. | | |
| BRT-3.04 | Tombol Kembali (`<`) dari Detail Berita | Tap tombol back (`<`) di kiri atas pada foto header Detail Berita. | Kembali ke halaman sebelumnya (**Kabar Jombang** atau **Home**) dengan posisi scroll dan filter terakhir tetap terjaga. | | |

#### E. Integrasi API, Deep-Link & Ketahanan Jaringan
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| BRT-4.01 | Integrasi & Konsistensi Data dengan Portal Web | Bandingkan 3 berita teratas di aplikasi JOSS Mobile dengan portal `jombangkab.go.id/berita`. | Judul, kategori, tanggal terbit, gambar, dan isi berita di mobile sinkron dengan data live portal web Pemkab Jombang. | | |
| BRT-4.02 | Akses Berita dari Push Notifikasi (Deep Link) | Kirim notifikasi berita via FCM lalu tap notifikasi saat app di background/terminated. | Aplikasi terbuka dan langsung mengarah ke halaman **Detail Berita** yang sesuai dengan payload notifikasi. | | |
| BRT-4.03 | Mode Offline pada Modul Berita | Matikan koneksi internet lalu buka halaman **Kabar Jombang** atau **Detail Berita**. | Menampilkan pesan error koneksi yang ramah beserta tombol **"Coba Lagi"** (atau menampilkan data cache terakhir jika offline cache aktif), tanpa *force close*. | | |
| BRT-4.04 | Penanganan Server / API Error (`500` / Timeout) | Simulasikan endpoint API berita gagal merespons / timeout. | Loading berhenti setelah batas timeout, muncul tampilan *Error State* + aksi coba ulang tanpa crash. | | |

---

### 9. Modul E-Office ASN (Khusus Pegawai — Presensi, Aktivitas, Verifikasi & TPP)

**Pra-Kondisi & Data Uji (Test Data):**
- **3 Jenis Akun Uji Keycloak:**
  1. **Akun Masyarakat Umum (`ROLE_WARGA_VERIFIED`)** — non-pegawai (untuk uji penolakan akses E-Office).
  2. **Akun Pegawai Staff (`ROLE_ASN` Non-Atasan)** — memiliki data presensi, RHK, dan aktivitas, tetapi **tidak memiliki hak verifikasi bawahan**.
  3. **Akun Kepala Bidang / Atasan (`ROLE_ASN` Atasan)** — membawahi minimal 2 pegawai staff yang memiliki aktivitas berstatus *Menunggu verifikasi*.
- Endpoint API E-Office (Presensi, RHK, Aktivitas, Verifikasi Bawahan, TPP) aktif dan terproteksi Bearer Token SSO Keycloak.
- Tersedia aturan rentang tanggal aktif pengisian aktivitas (mis. `19-10-2026 s.d. 23-10-2026` sesuai kebijakan unit kerja).

#### A. Kontrol Akses & Halaman Utama E-Office
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| EO-01 | Pembatasan Akses untuk Warga Non-Pegawai | Login menggunakan akun **Masyarakat Umum** (bukan ASN), lalu cek katalog layanan / coba akses **E-Office**. | Menu **E-Office** tidak ditampilkan bagi warga umum (atau jika tampil, akses ditolak dengan pesan *"Layanan khusus Pegawai/ASN Pemkab Jombang"*). | | |
| EO-02 | Akses Masuk E-Office oleh Pegawai/ASN | Login dengan akun **Pegawai (Staff / Kepala Bidang)** lalu tap menu **E-Office** pada **Layanan Digital Populer**. | Membuka halaman utama **E-Office** tanpa login ulang; menampilkan foto profil, **NIP**, **Nama Lengkap & Gelar**, **Nama OPD**, dan **Jabatan** dengan benar. | | |
| EO-03 | Role Kepala Bidang — Tombol Verifikasi Aktif | Login sebagai **Kepala Bidang**, buka halaman utama E-Office. | Keempat menu **Layanan Utama** (**Presensi**, **Aktivitas**, **Verifikasi Aktivitas**, **TPP**) tampil aktif dan dapat ditekan. | | |
| EO-04 | Role Staff — Tombol Verifikasi Disabled | Login sebagai **Staff**, buka halaman utama E-Office dan coba tap tombol **Verifikasi Aktivitas**. | Tombol **Verifikasi Aktivitas** tampil dalam kondisi **disabled** (abu-abu pudar) dan tidak membuka halaman verifikasi saat ditekan; tombol **Presensi**, **Aktivitas**, dan **TPP** tetap aktif. | | |
| EO-05 | Kartu "Presensi Hari Ini" di Dashboard E-Office | Periksa bagian **Presensi Hari Ini** pada halaman utama E-Office. | Menampilkan kartu **Presensi Masuk** dan **Presensi Pulang** secara akurat (jam aktual, jadwal kerja, dan lencana status seperti `Tepat Waktu` atau `Belum Presensi`). | | |

#### B. Modul Presensi (Read-Only Rekap & Histori)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| EO-1.01 | Buka Halaman Presensi | Dari Layanan Utama E-Office, tap menu **Presensi**. | Membuka halaman **Presensi** (breadcrumb `Home > e-Office > Presensi`), menampilkan kartu identitas pegawai, pemilih periode bulan, ringkasan metrik, status **HARI INI**, dan **Rekap Presensi**. | | |
| EO-1.02 | Verifikasi Mode Read-Only (Hanya Histori) | Periksa seluruh komponen dan tombol aksi di halaman **Presensi**. | Halaman murni menampilkan status & list histori presensi saja (tidak ada tombol clock-in/clock-out atau kamera di modul ini). | | |
| EO-1.03 | Ringkasan Metrik & Bagian "HARI INI" | Periksa kartu **Jumlah Hari**, **Hari Efektif**, **Jumlah Presensi**, serta kartu **HARI INI**. | Angka ringkasan dan jadwal pada kartu **HARI INI** sesuai dengan jadwal kerja pegawai (mis. Masuk `07.30 WIB` / Pulang `16.00 WIB`) dan data backend. | | |
| EO-1.04 | Daftar Histori & Status Kehadiran | Scroll daftar **Rekap Presensi** per tanggal. | Setiap hari menampilkan pasangan **Presensi Masuk** dan **Presensi Pulang** lengkap dengan jam aktual, jam jadwal, dan badge status akurat (`Tepat Waktu` hijau, `Terlalu Cepat` / `Terlambat` merah, `Belum Presensi` abu-abu). | | |
| EO-1.05 | Navigasi Ganti "Periode Bulan" (`<` / `>`) | Tap tombol panah kiri (`<`) atau kanan (`>`) pada **Periode Bulan** (mis. dari Oktober ke September). | Data ringkasan metrik dan daftar histori presensi diperbarui sesuai bulan terpilih; bulan yang belum memiliki data menampilkan *Empty State* ramah. | | |

#### C. Modul Aktivitas Pegawai (List, Detail, Input, Ubah & Hapus)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| EO-2.01 | Load Daftar & Ringkasan Aktivitas Bulanan | Dari Layanan Utama E-Office, tap menu **Aktivitas**. | Membuka halaman **Aktivitas**; menampilkan kartu identitas, **Periode Bulan**, metrik (**Total Aktivitas**, **Disetujui**, **Pending**), dan daftar rekap aktivitas yang konsisten secara hitungan. | | |
| EO-2.02 | Perbedaan Kartu Pending vs Disetujui/Ditolak | Periksa tampilan kartu aktivitas berstatus `Menunggu verifikasi`, `Disetujui`, dan `Ditolak`. | Kartu `Menunggu verifikasi` menampilkan tombol **`Ubah`** & **`Hapus`**; kartu `Disetujui` dan `Ditolak` tidak menampilkan `Ubah`/`Hapus`, melainkan menampilkan kotak **`Catatan Verifikator`** beserta tanggal, jam, dan nama verifikator. | | |
| EO-2.03 | Buka Halaman "Detail Aktivitas" | Tap salah satu item kartu aktivitas di daftar rekap. | Membuka halaman **Detail Aktivitas** yang menampilkan **Rencana Hasil Kerja (RHK)**, **Beban Kerja**, status, judul, deskripsi, **Jenis Aktivitas**, **Durasi**, **Poin**, dan tombol **`Ubah`**/**`Hapus`** (jika masih pending). | | |
| EO-2.04 | Buka Form "Tambah Aktivitas" | Tap tombol melingkar (*FAB*) ikon pensil di kanan bawah halaman **Aktivitas**. | Muncul bottom sheet **`Tambah Aktivitas`** dengan field: `Tanggal Aktivitas`, `Pilih RHK`, `Pilih Aktivitas`, `Durasi` (jam & menit), `Deskripsi Aktivitas`, info `Beban Kerja Anda` & `Nilai Aktivitas Anda`, serta tombol `Batal` dan `Simpan`. | | |
| EO-2.05 | Validasi Batas Rentang Tanggal Aktivitas | Tap field **`Tanggal Aktivitas`** dan coba pilih tanggal di luar rentang yang diizinkan (mis. di luar window `19-10-2026` s.d. `23-10-2026`). | Date picker hanya mengizinkan pemilihan tanggal dalam rentang kebijakan yang ditentukan backend (tanggal di luar rentang *disabled*/ditolak). | | |
| EO-2.06 | Validasi Field Wajib & Durasi Kosong | Kosongkan salah satu field (`Tanggal`, `RHK`, `Aktivitas`, `Deskripsi`) atau isi `Durasi` `0 jam 0 menit`, lalu tap **`Simpan`**. | Proses simpan ditolak dan muncul pesan validasi pada field yang kosong/durasi bernilai nol. | | |
| EO-2.07 | Input Aktivitas Baru Berhasil | Isi seluruh field valid (`Tanggal`, `Pilih RHK`, `Pilih Aktivitas`, `Durasi`, `Deskripsi Aktivitas`) lalu tap **`Simpan`**. | Bottom sheet tertutup; data tersimpan ke server; aktivitas baru muncul di daftar rekap dengan status **`Menunggu verifikasi`** dan angka metrik `Total Aktivitas` serta `Pending` bertambah. | | |
| EO-2.08 | Batal Input Aktivitas | Isi sebagian form **`Tambah Aktivitas`** lalu tap **`Batal`**. | Bottom sheet tertutup tanpa menyimpan data ke server. | | |
| EO-2.09 | Ubah Aktivitas (Status Pending) | Tap **`Ubah`** pada aktivitas berstatus `Menunggu verifikasi`, ubah deskripsi/durasi, lalu tap **`Simpan`**. | Form terisi data sebelumnya (*pre-filled*); perubahan tersimpan dan tampilan daftar/detail langsung terbarui. | | |
| EO-2.10 | Hapus Aktivitas (Status Pending) | Tap **`Hapus`** pada aktivitas berstatus `Menunggu verifikasi` lalu konfirmasi penghapusan. | Muncul dialog konfirmasi hapus; jika disetujui, aktivitas terhapus dari daftar & database, serta metrik hitungan berkurang sesuai data terbaru. | | |
| EO-2.11 | Ganti "Periode Bulan" pada Aktivitas | Tap tombol `<` atau `>` pada **Periode Bulan** di halaman **Aktivitas**. | Metrik dan daftar rekap aktivitas diperbarui sesuai periode bulan yang dipilih. | | |

#### D. Modul Verifikasi Aktivitas (Khusus Role Kepala Bidang / Atasan)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| EO-3.01 | Buka Daftar Bawahan | Login sebagai **Kepala Bidang**, tap menu **Verifikasi Aktivitas**. | Menampilkan halaman **Verifikasi Aktivitas** dengan pemilih **Periode Bulan** dan **Daftar Bawahan** (foto, Nama, NIP, Jabatan, jumlah `SETUJU`/`TOLAK`/`PENDING`, serta progress bar **Capaian Aktivitas Bulanan**). | | |
| EO-3.02 | Akurasi Perhitungan Poin & Persentase Bawahan | Periksa angka `SETUJU`/`TOLAK`/`PENDING`, jumlah poin, dan persentase pada kartu bawahan. | Total poin disetujui + pending + ditolak serta persentase capaian poin terhadap target bulanan konsisten antara layar daftar bawahan dan layar rekap detail bawahan. | | |
| EO-3.03 | Buka Rekap Aktivitas Bawahan | Tap salah satu kartu pegawai bawahan pada daftar. | Menampilkan ringkasan profil & capaian poin bawahan di bagian atas serta daftar **Rekap Aktivitas** bawahan tersebut. | | |
| EO-3.04 | Verifikasi Satuan — Setujui Aktivitas | Pada aktivitas bawahan berstatus `Menunggu verifikasi`, tap tombol **`Verifikasi`**, pilih **`Setujui`**, isi catatan (opsional), lalu tap **`Simpan`**. | Status aktivitas berubah menjadi **`Disetujui`**, tombol `Verifikasi` & checkbox hilang, dan poin capaian bawahan bertambah secara real-time. | | |
| EO-3.05 | Verifikasi Satuan — Tolak Aktivitas | Tap tombol **`Verifikasi`**, pilih **`Tolak`**, uji kosongkan catatan lalu isi **`Catatan Verifikator`** yang jelas, lalu tap **`Simpan`**. | Penolakan wajib disertai catatan verifikator yang jelas; setelah disimpan status berubah menjadi **`Ditolak`** dan catatan tersimpan. | | |
| EO-3.06 | Multi-Select / Bulk Verification (`Pilih semua`) | Centang satu atau beberapa aktivitas pending (atau centang **`Pilih semua`**), lalu tap tombol **`Verifikasi X Aktivitas`**. | Tombol aksi menampilkan jumlah item tercentang (`Verifikasi 1 Aktivitas`, dst.) dan memproses persetujuan/penolakan secara massal sesuai pilihan verifikator. | | |
| EO-3.07 | Sinkronisasi Hasil Verifikasi ke Akun Staff | Login kembali sebagai **Staff** pemilik aktivitas yang barusan diverifikasi, lalu buka menu **Aktivitas**. | Status aktivitas di akun Staff sudah berubah menjadi **`Disetujui`** / **`Ditolak`** lengkap dengan **`Catatan Verifikator`** dan nama atasan penyetuju/penolak; tombol `Ubah`/`Hapus` tidak lagi muncul. | | |

#### E. Modul TPP — Tambahan Penghasilan Pegawai (Dynamic HTML Response dari API)
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| EO-4.01 | Akses & Pemanggilan API TPP (Staff & Kepala Bidang) | Tap menu **TPP** pada **Layanan Utama** di halaman utama E-Office dengan akun Pegawai/ASN aktif. | Aplikasi menembak endpoint API TPP Pemkab Jombang dengan header **Bearer Token SSO Keycloak** yang valid, menampilkan loading indikator, lalu memuat halaman **TPP**. | | |
| EO-4.02 | Rendering Respons HTML Dinamis dari API | Pastikan API mengembalikan respons berformat **HTML** rincian TPP pegawai, lalu amati tampilannya di layar HP. | Konten HTML ter-render utuh dan rapi (tabel, angka nominal, potongan, total, serta CSS styling tampil baik dan responsif; bukan tampil sebagai teks mentah tag `<html>`/`<table>`). | | |
| EO-4.03 | Dinamisme Struktur HTML Tanpa Update Aplikasi | Ubah struktur tabel, kolom, atau teks pada respons HTML di sisi backend Jombang, lalu buka ulang menu **TPP**. | Tampilan TPP di aplikasi langsung berubah mengikuti format HTML terbaru dari server tanpa perlu modifikasi kode atau update versi aplikasi mobile. | | |
| EO-4.04 | Scroll Konten Panjang/Lebar & Navigasi Kembali | Scroll konten HTML TPP (vertikal maupun horizontal bila tabel lebar), lalu tap tombol back (`<`) aplikasi. | Scroll berjalan mulus tanpa *glitch* atau teks terpotong, dan tombol kembali membawa pengguna balik ke halaman utama **E-Office** dengan lancar. | | |
| EO-4.05 | Penanganan Data TPP Kosong / Belum Tersedia | Uji dengan akun/periode yang belum memiliki data TPP atau respons HTML kosong dari API. | Aplikasi menampilkan pesan informatif (*Empty State*) bahwa data TPP belum tersedia, bukan layar putih kosong (*blank screen*). | | |
| EO-4.06 | Penanganan Error API, Token Expired & Offline pada TPP | Simulasikan token expired (`401`), non-ASN (`403`), server error (`500`), atau kondisi offline saat membuka **TPP**. | Token `401` memicu refresh otomatis; akses non-ASN ditolak (`403`); kondisi offline/error `500` menampilkan *Error State* ramah + tombol **"Coba Lagi"** (bukan halaman error HTML mentah/crash). | | |

#### F. Keamanan Role, Konsistensi State & Ketahanan Jaringan E-Office
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| EO-5.01 | Proteksi API Endpoint Verifikasi terhadap Token Staff | Panggil endpoint daftar bawahan / submit verifikasi aktivitas secara langsung memakai Bearer Token akun **Staff** (uji keamanan/API). | Backend wajib menolak request dengan status **`403 Forbidden`** (bukan hanya disembunyikan di UI). | | |
| EO-5.02 | Penanganan Offline pada Modul E-Office | Matikan koneksi internet lalu buka **Presensi**, **Aktivitas**, atau **Verifikasi Aktivitas**, atau saat tap **`Simpan`**. | Menampilkan pesan error koneksi yang ramah + tombol coba lagi; tidak terjadi *force close* dan form input tidak langsung hilang. | | |
| EO-5.03 | Penanganan Timeout / Error Server (`500`) | Simulasikan API E-Office mengalami timeout atau error server saat memuat data atau menyimpan aktivitas. | Loading berhenti setelah timeout, menampilkan pesan gagal yang jelas, dan tidak menyebabkan data terduplikasi. | | |

---

### 10. Modul Direktori Point-of-Interest (POI) & Navigasi Google Maps

**Pra-Kondisi & Data Uji (Test Data):**
- Endpoint Master Data POI dari Diskominfo Jombang aktif dan berisi daftar lokasi fasilitas publik/wisata di Kab. Jombang (nama tempat, kategori, alamat, deskripsi, koordinat `latitude` & `longitude`, dan URL foto galeri).
- Perangkat uji memiliki aplikasi **Google Maps** terpasang (serta skenario uji jika Google Maps tidak terpasang / dinonaktifkan).
- Pengujian dilakukan dalam kondisi izin lokasi (GPS) **diizinkan** dan **ditolak**.

#### A. Akses Masuk, Peta Interaktif & Izin Lokasi
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| POI-01 | Masuk dari Widget Beranda "Jelajahi Tempat Iconic" | Pada halaman **Home**, tap area peta atau kolom **"Tekan disini untuk mencari"** pada bagian **Jelajahi Tempat Iconic**. | Membuka halaman peta interaktif **Direktori POI** full-screen secara mulus. | | |
| POI-02 | Tampilan Marker POI & Posisi Pengguna (GPS Aktif) | Izinkan akses lokasi (GPS) saat membuka halaman POI. | Peta menampilkan titik posisi pengguna saat ini serta seluruh pin/marker lokasi POI di wilayah Kab. Jombang dari data API. | | |
| POI-03 | Penanganan Izin Lokasi Ditolak / GPS Mati | Tolak izin lokasi atau matikan GPS perangkat lalu buka halaman POI. | Aplikasi tidak crash; muncul pesan izin lokasi yang ramah, dan peta tetap menampilkan area default **Kabupaten Jombang** beserta marker POI. | | |
| POI-04 | Tombol Re-Center / Lokasi Saya | Geser peta menjauh dari posisi pengguna, lalu tap tombol target/re-center di kanan atas. | Kamera peta kembali memusatkan tampilan ke titik koordinat pengguna saat ini (jika GPS aktif). | | |
| POI-05 | Tombol Kembali (`<`) | Tap tombol back (`<`) di kiri atas peta POI. | Kembali ke halaman **Home** dengan lancar. | | |

#### B. Pencarian & Filter Kategori POI
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| POI-1.01 | Filter Chip Kategori POI | Tap salah satu chip kategori (mis. **Taman Kota**, **Pasar**, **Wisata**, **Kesehatan**) di bagian bawah peta. | Pin/marker pada peta terfilter hanya menampilkan lokasi sesuai kategori terpilih; tap ulang / pilih "Semua" mengembalikan seluruh marker. | | |
| POI-1.02 | Pencarian Nama POI | Ketik nama lokasi (mis. `"Alun-Alun"`) pada kolom **`Cari point of interest dari Jombang disini..`**. | Menampilkan hasil lokasi yang cocok dan memusatkan peta / membuka detail lokasi terpilih. | | |
| POI-1.03 | Pencarian POI Tidak Ditemukan (Empty State) | Ketik kata kunci lokasi yang tidak ada di master data (mis. `"LokasiFiktif123"`). | Menampilkan pesan *"Lokasi tidak ditemukan"* secara ramah tanpa error/crash. | | |
| POI-1.04 | Pencarian Suara (Ikon Mikrofon) | Tap ikon mikrofon pada kolom pencarian POI (jika fitur diaktifkan). | Meminta izin mikrofon dan mengubah suara menjadi teks pencarian; jika belum masuk scope rilis, pastikan tidak menyebabkan crash / ikon disesuaikan. | | |

#### C. Detail Informasi POI & Navigasi ke Google Maps
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| POI-2.01 | Buka Bottom Sheet Detail POI | Tap salah satu marker POI di peta (contoh: **Alun-Alun Kabupaten Jombang**). | Muncul bottom sheet detail berisi: Nama Lokasi, Badge Kategori, Alamat Lengkap, Deskripsi, Galeri Foto, tombol Share, dan tombol **`Rute ke Sana`**. | | |
| POI-2.02 | Geser Galeri Foto & Tutup Detail (`X`) | Swipe galeri foto ke kiri/kanan pada detail POI, lalu tap tombol **`X`** (atau swipe sheet ke bawah). | Foto galeri bergeser mulus (foto rusak menampilkan placeholder rapi); tombol `X` menutup bottom sheet kembali ke tampilan peta. | | |
| POI-2.03 | Navigasi "Rute ke Sana" ke Aplikasi Google Maps | Pada bottom sheet detail POI, tap tombol **`Rute ke Sana`**. | Aplikasi meluncurkan **Google Maps** (via Intent / `url_launcher`) dengan koordinat tujuan `latitude, longitude` POI terpilih terisi otomatis sehingga pengguna langsung siap memulai navigasi rute. | | |
| POI-2.04 | Fallback Jika Aplikasi Google Maps Tidak Terpasang | Uji tap **`Rute ke Sana`** pada perangkat tanpa aplikasi Google Maps (atau app Maps dinonaktifkan). | Aplikasi tidak crash; URL diarahkan membuka peta Google Maps melalui browser perangkat secara aman. | | |
| POI-2.05 | Fitur Bagikan Lokasi (Tombol Share) | Tap ikon **Share** di sebelah kiri tombol `Rute ke Sana`. | Membuka dialog share native OS dengan teks nama lokasi, alamat, dan tautan koordinat Google Maps yang valid. | | |

#### D. Ketahanan Jaringan & Edge Cases POI
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| POI-3.01 | Mode Offline Saat Membuka Direktori POI | Matikan koneksi internet lalu buka **Jelajahi Tempat Iconic**. | Menampilkan peringatan tidak ada koneksi internet / gagal memuat data peta & POI beserta tombol **"Coba Lagi"**, tidak *force close*. | | |
| POI-3.02 | API Master POI Error / Timeout | Simulasikan endpoint master POI mengembalikan error `500` atau timeout. | Menampilkan *Error State* yang ramah dan tombol muat ulang; navigasi keluar tetap berfungsi normal. | | |

---

### 11. Modul BUTTON TELEPON (Call Center Darurat 112)

**Pra-Kondisi & Data Uji (Test Data):**
- Nomor darurat resmi terdaftar di aplikasi (utama: **`112`** Call Center Jombang Siaga).
- Perangkat uji Android & iOS memiliki aplikasi bawaan Telepon (*Phone Dialer*).
- Pengujian mencakup kondisi pengguna sudah login (Warga/ASN) maupun guest/belum login (jika bottom navigation dapat diakses).

| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| BTN-01 | Tampilan & Aksesibilitas Tombol "Call 112" | Periksa **Bottom Navigation Bar** pada halaman utama aplikasi (Home, Layanan, Profile, dll.). | Menu **`Call 112`** tampil jelas dengan ikon telepon berwarna aksen merah darurat dan mudah dijangkau dari tab utama. | | |
| BTN-02 | Muncul Pop-up Konfirmasi Saat Diklik | Tap menu **`Call 112`** pada Bottom Navigation Bar. | Aplikasi **tidak langsung menelepon**, melainkan memunculkan **Pop-up Dialog Konfirmasi** (berisi info panggilan darurat 112 serta tombol **`Ya`** / Hubungi dan **`Batal`** / Tidak). | | |
| BTN-03 | Batalkan Panggilan dari Pop-up (`Batal` / Tap Luar) | Pada pop-up konfirmasi `Call 112`, tap tombol **`Batal`** (atau tekan tombol Back). | Pop-up tertutup bersih, pengguna tetap berada di halaman sebelumnya, dan aplikasi Telepon tidak terbuka. | | |
| BTN-04 | Konfirmasi "Ya" Membuka Phone Dialer dengan Nomor `112` | Tap **`Call 112`** lalu pilih **`Ya`** pada pop-up konfirmasi. | Aplikasi memanggil intent `tel:112` (`url_launcher`) dan membuka **Phone Dialer bawaan OS** (Android/iOS) dengan angka **`112`** sudah terisi otomatis siap panggil. | | |
| BTN-05 | Kembali ke Aplikasi JOSS Setelah Dari Phone Dialer | Setelah Phone Dialer terbuka (atau setelah panggilan dibatalkan/selesai), kembali ke aplikasi JOSS Mobile. | Aplikasi JOSS Mobile tetap berjalan normal pada halaman terakhir (sesi login tidak ter-reset dan tidak *freeze*). | | |
| BTN-06 | Ketersediaan Tanpa Koneksi Internet (Offline) | Matikan internet/Wi-Fi (tetap ada sinyal seluler), lalu tap **`Call 112`** → **`Ya`**. | Pop-up konfirmasi dan pengalihan ke Phone Dialer `112` tetap berfungsi normal karena tidak bergantung pada koneksi internet API. | | |
| BTN-07 | Penanganan Perangkat Tanpa Fitur Telepon (Tablet / Non-Dialer) | Uji tap **`Call 112`** → **`Ya`** pada perangkat/tablet/emulator yang tidak mendukung aplikasi telepon (`canLaunchUrl == false`). | Aplikasi tidak crash/*force close* dan menampilkan pesan error ramah (mis. *"Perangkat tidak mendukung panggilan telepon, silakan hubungi 112 secara manual"*). | | |

---

### 12. Modul Presensi Non-ASN (Geofencing GPS, Swafoto & Riwayat)

**Pra-Kondisi & Data Uji (Test Data):**
- **Akun Uji:** Akun **Tenaga Kerja Non-ASN** yang aktif di SSO Keycloak & terdaftar pada titik lokasi/OPD penempatan, serta akun **Warga Umum** (untuk uji pembatasan akses).
- Endpoint API Presensi Non-ASN (status hari ini, `clock-in`, `clock-out`, riwayat bulanan) aktif.
- Perangkat uji dengan izin **Lokasi (GPS)** & **Kamera**, serta skenario perangkat uji di dalam radius kantor, di luar radius kantor, GPS mati, menggunakan *Fake GPS / Mock Location*, dan perangkat *rooted* / *custom ROM*.

#### A. Kontrol Akses, Peta GPS, Geofencing & Keamanan Perangkat
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PNA-01 | Pembatasan Akses Khusus Tenaga Kerja Non-ASN | Login sebagai **Warga Umum** (non-pegawai), lalu cek/coba akses menu **Presensi Non ASN** di kategori **Kepegawaian**. | Menu tidak ditampilkan atau akses ditolak dengan pesan *"Layanan khusus Tenaga Kerja Non-ASN Pemkab Jombang"*. | | |
| PNA-02 | Tampilan Halaman Utama Presensi Non-ASN (GPS Aktif) | Login sebagai **Non-ASN**, aktifkan GPS di dalam radius kantor, lalu tap **Presensi Non ASN**. | Peta menampilkan pin lokasi & status **`GPS Sudah Aktif`** (hijau), tanggal & jam real-time WIB, alamat terdeteksi, tab **`Presensi Masuk`** / **`Presensi Pulang`**, tombol **`KIRIM PRESENSI MASUK`**, dan kartu status hari ini. | | |
| PNA-03 | Penanganan "GPS Belum Aktif" / Izin Lokasi Ditolak | Matikan GPS perangkat atau tolak izin lokasi lalu buka **Presensi Non ASN**. | Indikator berubah menjadi **`GPS Belum Aktif`** (merah); tombol kirim presensi diblokir dan muncul arahan untuk mengaktifkan GPS/izin lokasi. | | |
| PNA-04 | Validasi Geofencing (Dalam vs Luar Radius Kantor) | Uji posisi di **dalam radius** kantor lalu uji di **luar radius** yang ditentukan. | Di dalam radius: tombol presensi dapat dilanjutkan ke kamera; di luar radius: sistem menolak dengan pesan jelas beserta informasi jarak/radius yang diizinkan. | | |
| PNA-05 | Keamanan Anti-Fake GPS (*Mock Location*) | Aktifkan aplikasi *Fake GPS* / *Mock Location* di opsi pengembang Android lalu coba tap **`KIRIM PRESENSI MASUK`** / **`PULANG`**. | Aplikasi mendeteksi lokasi palsu (`isFromMockProvider` / aplikasi mock terpasang), memblokir aksi presensi, dan menampilkan peringatan pelanggaran keamanan. | | |
| PNA-06 | Keamanan Anti-Root / Custom ROM | Jalankan modul Presensi Non-ASN pada perangkat yang di-*root* (Magisk/SuperSU) atau *custom ROM*. | Layer keamanan mendeteksi perangkat tidak standar dan memblokir pengiriman presensi sesuai kebijakan keamanan aplikasi. | | |

#### B. Alur Presensi Masuk, Kamera Swafoto & Pratinjau
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PNA-1.01 | Buka Kamera "Verifikasi Presensi" | Pada tab **`Presensi Masuk`** dengan GPS valid di dalam radius, tap **`KIRIM PRESENSI MASUK`**. | Meminta izin kamera (jika belum) lalu membuka kamera depan **`Verifikasi Presensi`** dengan instruksi posisi wajah di dalam layar. | | |
| PNA-1.02 | Penanganan Izin Kamera Ditolak | Tolak izin kamera saat membuka **Verifikasi Presensi**. | Muncul dialog informatif mengarahkan ke Pengaturan izin kamera tanpa *force close*. | | |
| PNA-1.03 | Capture Swafoto & Layar "Pratinjau Verifikasi Presensi" | Ambil swafoto pada layar kamera. | Muncul layar **`Pratinjau Verifikasi Presensi`** menampilkan hasil foto, checklist panduan (*foto jelas, pencahayaan baik, wajah terlihat utuh tanpa topi/masker*), serta tombol **`Ulangi`** dan **`Simpan & Kirim Sekarang`**. | | |
| PNA-1.04 | Fungsi Tombol "Ulangi" Foto | Pada layar pratinjau, tap **`Ulangi`**. | Kembali ke kamera **`Verifikasi Presensi`** untuk mengambil foto ulang (foto lama tidak dikirim). | | |
| PNA-1.05 | Kirim Presensi Masuk Berhasil | Pada layar pratinjau dengan foto jelas, tap **`Simpan & Kirim Sekarang`**. | Loading tampil; API `clock-in` (`lat`, `lng`, `timestamp`, `foto selfie`) sukses; kembali ke layar utama dengan kartu **`Presensi Masuk`** terupdate jam aktual & status (`Tepat Waktu` / `Terlambat`). | | |
| PNA-1.06 | Cegah Double Presensi Masuk di Hari yang Sama | Setelah Presensi Masuk berhasil tercatat, coba lakukan Presensi Masuk lagi pada hari yang sama. | Sistem mencegah presensi masuk ganda (tombol nonaktif / muncul info sudah presensi masuk hari ini). | | |

#### C. Alur Presensi Pulang
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PNA-2.01 | Beralih ke Tab "Presensi Pulang" | Tap tab **`Presensi Pulang`** di atas panel waktu. | Tab aktif berubah menjadi merah, tombol aksi berubah menjadi **`KIRIM PRESENSI PULANG`** (merah), dan kartu **`Presensi Masuk`** menampilkan catatan jam masuk hari ini. | | |
| PNA-2.02 | Kirim Presensi Pulang (Tepat Waktu vs Terlalu Cepat) | Lakukan swafoto dan **`Simpan & Kirim Sekarang`** untuk Pulang (uji sebelum jadwal `16.00 WIB` dan pada/setelah jadwal). | API `clock-out` berhasil; jika sebelum jadwal berstatus **`Terlalu Cepat`** (merah), jika sesuai jadwal berstatus **`Tepat Waktu`** (hijau) pada kartu hari ini. | | |
| PNA-2.03 | Uji Presensi Pulang Sebelum Presensi Masuk | Coba kirim **Presensi Pulang** pada hari di mana user belum melakukan **Presensi Masuk**. | Berperilaku sesuai aturan kepegawaian Non-ASN yang ditetapkan (ditolak dengan pesan *"Harap lakukan presensi masuk terlebih dahulu"* atau dicatat sesuai kebijakan backend). | | |

#### D. Riwayat / Rekap Presensi Non-ASN
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PNA-3.01 | Buka Sheet "Rekap Presensi" | Tap atau tarik ke atas panel **`Riwayat Presensi`** (*"Cek catatan presensi Anda"*). | Membuka sheet **`Rekap Presensi`** menampilkan status **`HARI INI`** (dengan jadwal yang sesuai) dan daftar harian kronologis tanpa duplikasi tanggal. | | |
| PNA-3.02 | Akurasi Jam, Jadwal & Badge Status | Periksa beberapa baris riwayat presensi masuk & pulang pada bulan berjalan. | Jam aktual, jam jadwal (`07.30 WIB` / `16.00 WIB`), dan lencana status (`Tepat Waktu`, `Terlalu Cepat`, `Terlambat`, `Belum Presensi`) sesuai dengan data backend. | | |
| PNA-3.03 | Empty State Riwayat Presensi | Buka **`Riwayat Presensi`** pada akun Non-ASN baru yang belum memiliki catatan kehadiran. | Menampilkan *Empty State* yang ramah tanpa error. | | |

#### E. Ketahanan Jaringan & Edge Cases Presensi Non-ASN
| No | Skenario Pengujian | Langkah Uji | Ekspektasi Hasil | Status (Pass/Fail) | Catatan |
|:---|:---|:---|:---|:---:|:---|
| PNA-4.01 | Koneksi Terputus Saat "Simpan & Kirim Sekarang" | Matikan internet tepat saat menekan **`Simpan & Kirim Sekarang`**. | Muncul pesan gagal koneksi yang jelas dengan tombol coba ulang; tidak terjadi *force close* dan tidak mengirim presensi ganda saat koneksi pulih. | | |
| PNA-4.02 | Timeout / Error Server (`500`) | Simulasikan API presensi timeout atau error server saat load status maupun saat upload swafoto. | Indikator loading berhenti sesuai timeout dan menampilkan pesan kesalahan yang ramah. | | |

---

## IV. Kesimpulan & Pengesahan

**Status UAT Akhir:**
- [ ] Diterima tanpa catatan (Lanjut ke Deployment / BAST)
- [ ] Diterima dengan catatan perbaikan minor (Tidak menghalangi *Go-Live*)
- [ ] Belum Diterima, butuh perbaikan major (UAT Ulang)

**Catatan Umum / Tindak Lanjut:**
*(Tuliskan rekapitulasi temuan bug atau revisi yang disepakati di sini)*
1. ........................................................................................
2. ........................................................................................
3. ........................................................................................


<br><br>
**Jombang, .................................... 2027**

| Disetujui Oleh (Klien) | Dibuat & Diserahkan Oleh (Tim Dev) |
| :---: | :---: |
| <br><br><br><br> | <br><br><br><br> |
| **(...........................................)** | **(...........................................)** |
| *Pemerintah Kab. Jombang* | *Project Manager / Lead Dev* |
