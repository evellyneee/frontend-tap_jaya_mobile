# TAP JAYA — Take Order & Pay

Sistem pemesanan makanan dan minuman digital berbasis mobile dan web dengan integrasi rekomendasi menu berbasis AI.

**Proyek Akhir Semester Ganjil 2026/2027**  
Program Studi Teknologi Informasi — Fakultas Vokasi, Universitas Brawijaya  
Kelas T3G

## 1. Anggota Kelompok

| Nama | NIM | Tim utama |
| --- | --- | --- |
| Elvien Dwi Shinta L.A | 253140707111105 | Mobile Application |
| Gunawan Siallagan | 253140707111096 | Mobile Application |
| Syifa Ananda Sukmana | 253140707111098 | Web Admin |
| Uus Uswatun | 253140707111100 | Web Admin |

## 2. Deskripsi dan Tujuan Aplikasi

TAP JAYA merupakan aplikasi pemesanan makanan dan minuman yang membantu pelanggan memilih menu, melakukan pemesanan dine-in atau takeaway, melakukan pembayaran, serta memantau status pesanan. Dashboard Web membantu administrator mengelola menu, pesanan, transaksi, dan informasi operasional kafe.

Tujuan pengembangan aplikasi:

- Mempermudah proses pemesanan dan pembayaran pelanggan.
- Mempermudah pengelolaan menu, pesanan, dan transaksi oleh administrator.
- Mengintegrasikan data Mobile Application dan Dashboard Web melalui backend dan database yang sama.
- Membantu pelanggan memilih menu melalui rekomendasi berbasis AI.

## 3. Fitur Utama

### Mobile Application

- Splash screen dan beranda.
- Pencarian dan filter kategori menu.
- Detail menu dan keranjang belanja.
- Pemesanan dine-in dan takeaway tanpa login pelanggan.
- Pembayaran, status pesanan, dan riwayat pesanan sesuai sesi penggunaan.
- Informasi kafe dan rekomendasi menu berbasis AI.

### Dashboard Web

- Login dan logout administrator.
- Dashboard ringkasan operasional.
- Manajemen pesanan dan pembaruan status pesanan.
- Manajemen menu (tambah, ubah, hapus).
- Upload gambar produk melalui Cloudinary.
- Laporan transaksi dan pendapatan.
- Pengaturan aplikasi.

### Artificial Intelligence

- Rekomendasi berdasarkan kategori, selera, dan anggaran.
- Penyaringan produk yang tersedia.
- Penampilan hasil dan alasan rekomendasi sesuai respons layanan AI.

## 4. Arsitektur Sistem dan Pemrograman

TAP JAYA menggunakan arsitektur Single Backend. Frontend Flutter dan Next.js mengakses backend Express melalui REST API. Backend utama mengelola database MySQL dan berkomunikasi dengan layanan AI Python. Cloudinary digunakan untuk penyimpanan gambar produk.

```mermaid
flowchart TD
    M[Mobile Application - Flutter] <-->|REST API| B[Backend - Express TypeScript]
    W[Dashboard Web - Next.js] <-->|REST API| B
    B <--> D[(MySQL)]
    B <--> C[Cloudinary]
    B <-->|HTTP API| A[AI Service - Python FastAPI]
```

Pemisahan tanggung jawab pemrograman:

- Mobile: antarmuka Flutter/Dart, model data, logika aplikasi, dan komunikasi API. Pola arsitektur spesifik (misalnya MVVM) perlu dikonfirmasi terhadap struktur kode final.
- Web: halaman dan komponen Next.js/React dengan TypeScript.
- Backend: pemrosesan logika sistem, akses database, autentikasi admin, serta integrasi layanan lain.
- AI: layanan FastAPI untuk pemrosesan rekomendasi.

## 5. Database dan Teknologi AI

### Database

MySQL dijalankan melalui Laragon pada lingkungan pengembangan. Data menu, pesanan, transaksi, dan administrator dikelola secara terpusat. Cloudinary menyimpan gambar produk. Pelanggan tidak wajib login; sesi mobile dapat dimulai kembali tanpa menghapus transaksi yang telah tersimpan di database.

### Artificial Intelligence

Sistem rekomendasi menggunakan Content-Based Filtering dengan TF-IDF dan Cosine Similarity. TF-IDF mengubah informasi tekstual menjadi representasi numerik, sedangkan Cosine Similarity mengukur kemiripan untuk membantu menentukan rekomendasi yang relevan. Backend utama menyediakan data produk untuk layanan AI dan meneruskan hasil rekomendasi kepada aplikasi mobile.

Alur integrasi: Flutter → Backend Express → AI FastAPI → Backend Express → Flutter.

Endpoint layanan AI yang tercantum dalam repository: `GET /` dan `POST /recommendations`. Dokumentasi API lokal: `http://127.0.0.1:8000/docs`.

## 6. Repository GitHub

- Frontend Web Admin: https://github.com/syifaananda22/tapjaya-web-admin
- Backend Web dan Mobile: https://github.com/syifaananda22/tapjaya-backend
- Frontend Mobile: https://github.com/evellyneee/frontend-tap_jaya_mobile
- AI Recommendation: https://github.com/evellyneee/tapjaya-ai

## 7. Panduan Menjalankan Aplikasi

### Prasyarat

- Git, Node.js dan npm.
- Flutter SDK, Android SDK, dan Android Emulator.
- Python dan pip.
- Laragon/MySQL serta konfigurasi Cloudinary.

Clone keempat repository berikut dalam folder kerja yang sama:

```bash
git clone https://github.com/syifaananda22/tapjaya-web-admin.git
git clone https://github.com/syifaananda22/tapjaya-backend.git
git clone https://github.com/evellyneee/frontend-tap_jaya_mobile.git
git clone https://github.com/evellyneee/tapjaya-ai.git
```

Jalankan setiap komponen pada terminal terpisah.

### A. Database

1. Jalankan MySQL melalui Laragon.
2. Buat database dan impor skema/data awal proyek yang disediakan tim.
3. Sesuaikan konfigurasi koneksi backend dengan database lokal.

> TODO: lengkapi nama database, lokasi file SQL/migrasi, dan langkah inisialisasi akun admin sesuai versi final.

### B. Layanan AI (Windows PowerShell)

```powershell
cd tapjaya-ai
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --reload --port 8000
```

Untuk Linux/macOS, aktivasi virtual environment menggunakan `source .venv/bin/activate`. Pastikan dokumentasi API dapat diakses melalui `http://127.0.0.1:8000/docs`.

### C. Backend Web dan Mobile

```bash
cd tapjaya-backend
npm ci
npm run dev
```

Sebelum menjalankan server, konfigurasi file `.env` lokal untuk koneksi MySQL, autentikasi, Cloudinary dan alamat layanan AI sesuai kode final. Pastikan database dan layanan AI aktif.

> TODO: sediakan `.env.example` tanpa rahasia, serta lengkapi nama variabel, port backend, dan konfigurasi AI yang benar. Jangan gunakan konfigurasi contoh sebagai kredensial asli.

### D. Frontend Dashboard Web

```bash
cd tapjaya-web-admin
npm ci
npm run dev
```

Buka alamat yang ditampilkan di terminal (umumnya `http://localhost:3000`). Pastikan URL API pada konfigurasi frontend mengarah ke backend yang aktif.

### E. Frontend Mobile Application

```bash
cd frontend-tap_jaya_mobile
flutter pub get
flutter devices
flutter run
```

Aktifkan Android Emulator terlebih dahulu. Untuk Android Emulator standar, backend pada komputer host biasanya diakses melalui `10.0.2.2` dengan port backend yang sesuai. Sesuaikan base URL API pada kode mobile. Jalankan backend dan layanan AI sebelum menguji rekomendasi.

Build APK release:

```bash
flutter build apk --release
```

Lokasi keluaran default: `build/app/outputs/flutter-apk/app-release.apk`.

> TODO: tambahkan tautan APK final dan konfigurasi endpoint production apabila tersedia. Build dan langkah instalasi di atas belum diuji ulang dalam penyusunan README ini.

## 8. Library dan Package

Daftar berikut berdasarkan manifest repository yang dapat diakses; periksa kembali apabila terdapat perubahan pada versi final.

| Komponen | Library/package utama |
| --- | --- |
| Web Admin | Next.js, React, React DOM, TypeScript, Tailwind CSS, lucide-react, recharts, exceljs, jspdf, xlsx |
| Backend | express, mysql2, bcryptjs, jsonwebtoken, cors, dotenv, multer, tsx, TypeScript |
| Mobile | Flutter, cupertino_icons, google_fonts, barcode_widget, share_plus, path_provider, http, shared_preferences |
| AI | fastapi, uvicorn, scikit-learn |

Manifest lengkap:

- [Web — package.json](https://github.com/syifaananda22/tapjaya-web-admin/blob/main/package.json)
- [Backend — package.json](https://github.com/syifaananda22/tapjaya-backend/blob/main/package.json)
- [Mobile — pubspec.yaml](https://github.com/evellyneee/frontend-tap_jaya_mobile/blob/main/pubspec.yaml)
- [AI — requirements.txt](https://github.com/evellyneee/tapjaya-ai/blob/main/requirements.txt)

## 9. Screenshot Web dan Mobile

Dokumentasi yang tercantum dalam README sebelumnya:

- [Screenshot Dashboard Web](https://drive.google.com/drive/folders/1BAPhHugyEC62rGEHClOB4kVtnKZsUKiu)
- [Screenshot Mobile Application](https://drive.google.com/drive/folders/1o1whSXWvbjDszBCTzzY414Aemk6GMlVp)

> TODO: pastikan dokumentasi menampilkan versi final UAS. Unggah gambar ke folder `docs/screenshots/` pada repository tempat README ini dipasang, lalu gunakan format `![Dashboard Web](docs/screenshots/web-dashboard.png)` dan `![Mobile Application](docs/screenshots/mobile-home.png)` setelah file tersedia.

## 10. Pembagian Tugas Anggota

| Nama | Tim | Kontribusi |
| --- | --- | --- |
| Syifa Ananda Sukmana | Web Admin | Pengembangan frontend dan backend Web Admin serta melakukan integrasi awal backend dengan Mobile Application. |
| Uus Uswatun | Web Admin | Pengembangan frontend dan backend Web Admin, melanjutkan dan menyempurnakan integrasi backend dengan Mobile Application, serta melakukan integrasi fitur AI. |
| Elvien Dwi Shinta L.A | Mobile Application | Pengembangan frontend Mobile Application serta penyusunan dan pengembangan kerangka awal sistem rekomendasi AI. |
| Gunawan Siallagan | Mobile Application | Pengembangan frontend Mobile Application serta revisi dan penyempurnaan desain UI/UX pada Figma sebelumnya. |

Pembagian tugas dilakukan secara kolaboratif. Tim Web Admin berfokus pada pengembangan frontend, backend, dan integrasi sistem, sedangkan tim Mobile Application berfokus pada pengembangan frontend Flutter, penyempurnaan desain UI/UX, serta pengembangan awal AI. Integrasi awal backend dengan Mobile Application dilakukan oleh Syifa, kemudian dilanjutkan dan disempurnakan oleh Uus. Seluruh anggota bekerja sama dalam pengembangan, pengujian, dan penyempurnaan sistem TAP JAYA.

## 11. Pengujian dan Catatan Pengembangan

Pengujian menggunakan Black Box Testing dengan 41 skenario yang mencakup Mobile Application, Dashboard Web, integrasi sistem, AI, penanganan kesalahan, keamanan, dan persistensi data. Pada pengujian awal terdapat 37 skenario berhasil dan 4 gagal. Setelah retesting, kendala integrasi dan gambar pesanan telah diperbaiki berdasarkan laporan kelompok. Fitur rekomendasi dapat digunakan, tetapi pengambilan data AI terkadang masih mengalami error sehingga konsistensinya perlu ditingkatkan.

## 12. Keamanan dan Pengumpulan

- Jangan unggah file `.env`, password database, token, atau API key ke repository publik.
- Gunakan `.gitignore` dan sediakan `.env.example` tanpa nilai rahasia. Apabila kredensial pernah terunggah, cabut atau rotasi kredensial tersebut dan bersihkan riwayat Git.
- Pastikan repository dan dokumentasi dapat diakses oleh dosen/asisten pengajar.
- Kumpulkan tautan GitHub dan hasil build aplikasi melalui e-learning kampus.

---

TAP JAYA — Take Order & Pay | Universitas Brawijaya | 2026
