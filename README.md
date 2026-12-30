# 🎓 Aplikasi Simulasi TKA SDN PULE 1 Kec. Kandat

![HTML5](https://img.shields.io/badge/HTML5-Single--File%20SPA-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Firestore%20%26%20Auth-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

<div align="center">
<img src="./logo.png" alt="Logo LENTERA SDN PULE 1" width="200" /></div>

Aplikasi web **Simulasi Tes Kemampuan Akademik (TKA)** berbasis arsitektur *serverless* satu file tunggal (*Single-File WebApp*) yang terintegrasi penuh dengan **Firebase Authentication** dan **Cloud Firestore** secara *real-time*.

---

## ✨ Fitur Utama

### 👨‍🎓 Portal Peserta Ujian
- **Antarmuka Modern & Responsif:** Halaman login dan verifikasi biodata peserta bergaya *split-card* modern yang terintegrasi dengan logo instansi secara otomatis.
- **Layar Ujian Split-Screen:** Pembagian panel wacana stimulus (kiri) dan butir soal (kanan) dengan *scrollbar* mandiri serta pengatur ukuran huruf (`A` kecil, sedang, besar).
- **Mendukung 4 Tipe Soal Asesmen:**
  1. **Pilihan Ganda Biasa (`PG`):** Satu jawaban benar.
  2. **Pilihan Ganda Kompleks (`PGK`):** Kotak ceklis dengan lebih dari satu jawaban benar.
  3. **Benar / Salah (`BS`):** Tabel multi-pernyataan berbasis wacana stimulus.
  4. **Menjodohkan (`MJ`):** Interaksi klik-pasangkan kolom kiri & kanan lengkap dengan garis penghubung SVG otomatis serta dropdown alternatif untuk layar sentuh.
- **Anti-Cheat Engine (Keamanan Ujian):**
  - Otomatis masuk ke mode Layar Penuh (*Fullscreen*).
  - Mendeteksi perpindahan tab, jendela, atau aplikasi lain (`visibilitychange` & `blur`).
  - Memblokir tombol pintas sistem (`ESC`, `F11`, `Alt`, `F12`, `Ctrl+C/V/P`) dan klik kanan.
  - Pencatatan log pelanggaran otomatis ke Firestore dan penghentian ujian otomatis jika melampaui batas toleransi.

### 🛡️ Panel Proktor / Admin
- **Sistem Autentikasi Hybrid:** Admin login menggunakan **Firebase Authentication (Email/Password)**, sedangkan peserta divalidasi langsung terhadap koleksi akun di **Cloud Firestore**.
- **Token Dinamis Otomatis:** Rotasi kode token ujian otomatis setiap **15 menit** (dilengkapi tombol ganti manual).
- **Editor Stimulus & Bank Soal:** *Rich Text Editor* untuk menyusun wacana stimulus (format huruf, perataan paragraf, daftar, dan sisip gambar) berdampingan dengan form input butir soal.
- **Manajemen Master Data:** Pengelolaan Data Ruang, Master Sesi & Jam, serta Pemetaan Jadwal Peserta per mata pelajaran (satuan maupun massal).
- **Import Siswa & Cetak Dokumen:** Import massal data siswa dari CSV/Excel serta preview cetak **Kartu Peserta** dan **Rekapitulasi Nilai** siap cetak A4.
- **Live Monitoring Real-Time:** Pemantauan status peserta (*Belum Login*, *Sudah Login*, *Sedang Mengerjakan*, *Selesai*), progres soal terjawab, log kecurangan, dan fitur *Reset Status* secara langsung.

---

## 📁 Struktur File Repositori

Susun file di dalam folder utama (*root*) repositori GitHub Anda sebagai berikut:

```text
├── index.html          # File utama aplikasi (hasil rename dari aplikasi_simulasi_tka_firebase.html)
├── logo.png            # Logo sekolah/instansi (otomatis menjadi logo header, kartu cetak, & favicon)
├── firestore.rules     # Aturan keamanan database Cloud Firestore
└── README.md           # Dokumentasi repositori
```

---

## 🚀 Panduan Instalasi & Deployment (Firebase + Vercel)

### 1. Konfigurasi Firebase Console
1. Buat proyek baru di [Firebase Console](https://console.firebase.google.com/).
2. Aktifkan **Authentication** > tab **Sign-in method** > aktifkan **Email/Password**, lalu tambahkan akun Proktor/Admin di tab **Users**.
3. Aktifkan **Firestore Database** dalam mode produksi, lalu buka tab **Rules** dan tempelkan seluruh isi file `firestore.rules`, kemudian klik **Publish**.
4. Masuk ke **Project Settings** (`⚙️`) > **Your apps** > pilih ikon Web (`</>`) dan salin objek `firebaseConfig`.

### 2. Pengaturan Mode Produksi di `index.html`
Buka file `index.html`, cari bagian konfigurasi di dalam tag `<script type="module">`, lalu ubah `IS_PREVIEW` menjadi `false` dan tempelkan `firebaseConfig` Anda:

```javascript
// KONFIGURASI APLIKASI
const IS_PREVIEW = false; // Wajib false saat deploy agar terhubung murni ke Firebase

// PASTE FIREBASE CONFIG ANDA DI SINI
const firebaseConfig = {
  apiKey: "API_KEY_ANDA",
  authDomain: "PROJECT_ID.firebaseapp.com",
  projectId: "PROJECT_ID",
  storageBucket: "PROJECT_ID.appspot.com",
  messagingSenderId: "SENDER_ID",
  appId: "APP_ID"
};
```

### 3. Deploy ke Vercel
1. Unggah `index.html`, `logo.png`, `firestore.rules`, dan `README.md` ke repositori GitHub ini.
2. Masuk ke [Vercel](https://vercel.com/), klik **Add New > Project**, pilih repositori GitHub ini, lalu klik **Deploy**.
3. Salin domain hasil deploy Vercel (contoh: `nama-proyek.vercel.app`), lalu daftarkan ke **Firebase Console > Authentication > Settings > Authorized domains** agar proses login Proktor/Admin diizinkan.

---

## 📝 Lisensi & Penggunaan
Dikembangkan untuk mendukung pelaksanaan Simulasi TKA di satuan pendidikan secara mandiri, cepat, dan terintegrasi *cloud*.
