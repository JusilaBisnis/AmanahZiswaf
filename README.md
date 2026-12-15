# AmanahZISWAF — Platform Digital Penghimpunan & Penyaluran ZISWAF

**AmanahZISWAF** adalah aplikasi web statis modern yang dirancang untuk memfasilitasi penghimpunan dan penyaluran dana **Zakat, Infaq, Sedekah, dan Wakaf (ZISWAF)** secara transparan, akuntabel, dan siap di-hosting langsung melalui **GitHub Pages** tanpa memerlukan server backend.

---

## Fitur Utama

1. **Beranda & Transparansi Mutasi Kas Real-Time**
   - Statistik penghimpunan, penyaluran, dan saldo kas tiap pos dana (Zakat, Infaq & Sedekah, Wakaf).
   - Daftar program penyaluran aktif lengkap dengan indikator progres capaian target.
   - Buku kas audit publik (`Kas Masuk` & `Kas Keluar`) yang diperbarui otomatis setiap ada transaksi.

2. **Kalkulator Zakat Syariah Interaktif**
   - Mendukung perhitungan **Zakat Penghasilan**, **Zakat Maal (Harta)**, dan **Zakat Fitrah**.
   - Acuan Nisab otomatis berdasarkan **85 gram emas murni** (harga emas per gram dapat disesuaikan).
   - Terintegrasi langsung dengan formulir penyaluran ZISWAF.

3. **Metode Pembayaran Muzakki & Bukti Setor ZISWAF (BSZ)**
   - **QRIS Instan:** Generator kode QR SVG lokal dengan timer hitung mundur 15 menit dan fitur unduh kode QR.
   - **Transfer Rekening Bank Syariah:** Pilihan rekening **BSI**, **Bank Muamalat**, dan **BCA Syariah** lengkap dengan tombol salin nomor rekening.
   - **Virtual Account Syariah:** Nomor VA otomatis per transaksi.
   - Penerbitan kwitansi **Bukti Setor ZISWAF (BSZ)** digital yang dapat dicetak atau disimpan ke PDF.

4. **Portal Login & Dashboard Terpadu (Amil & Mustahik)**
   - **Dashboard Amil:** Memantau riwayat setoran dana Muzakki secara real-time (lengkap dengan detail kontak, program tujuan, metode bayar, dan arsip Bukti Setor ZISWAF), memverifikasi pengajuan Mustahik, menyetujui pencairan dana, serta fitur **Ekspor/Impor Cadangan Data JSON**.
   - **Dashboard Mustahik:** Pendaftaran akun Mustahik baru, pengajuan permohonan bantuan sesuai kategori Asnaf, serta pemantauan status verifikasi.

---

## Struktur Repositori

```text
amanahziswaf/
├── index.html      # Aplikasi web utama (HTML, Tailwind CSS, & JavaScript terpadu)
├── README.md       # Dokumentasi proyek & panduan deployment GitHub Pages
├── .nojekyll       # Menonaktifkan pemrosesan Jekyll pada GitHub Pages
├── .gitignore      # Daftar file sistem/editor yang diabaikan Git
└── LICENSE         # Lisensi MIT
```

---

## Cara Deploy ke GitHub Pages

1. **Buat Repositori Baru di GitHub**
   - Masuk ke akun GitHub Anda, lalu klik **New repository** (misalnya bernama `amanahziswaf`).
   - Pilih visibilitas **Public** dan klik **Create repository**.

2. **Unggah Seluruh File**
   - Ekstrak file `.zip` ini terlebih dahulu.
   - Pada halaman repositori GitHub Anda, klik **uploading an existing file**.
   - Seret dan lepas seluruh file (`index.html`, `README.md`, `.nojekyll`, `.gitignore`, `LICENSE`) ke halaman unggah, lalu klik **Commit changes**.

3. **Aktifkan GitHub Pages**
   - Buka tab **Settings** pada repositori Anda.
   - Pada menu samping kiri, klik **Pages**.
   - Di bagian **Build and deployment** > **Source**, pilih **Deploy from a branch**.
   - Pilih branch **`main`** dan folder **`/ (root)`**, lalu klik **Save**.

4. **Akses Situs Anda**
   - Tunggu sekitar 1–2 menit, lalu muat ulang halaman **Pages**. Tautan situs aktif Anda akan muncul di bagian atas (`https://<username>.github.io/amanahziswaf/`).
