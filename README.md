# Sinyal-dan-Sistem-MATLAB

Repositori ini berisi kumpulan kode program MATLAB, grafik hasil simulasi, dan dokumentasi analisis dari **12 Modul Praktikum Sinyal dan Sistem**. Seluruh percobaan mencakup pengolahan sinyal waktu kontinyu maupun diskrit, analisis domain frekuensi, hingga perancangan filter digital.

---

## 📚 Daftar Modul Praktikum

| No | Topik Praktikum | Ringkasan Materi & Implementasi MATLAB |
| :-: | :--- | :--- |
| **01** | **Operasi Dasar MATLAB** | Manipulasi vektor & matriks, bilangan acak (`randi`, `randn`), plotting grafik 2D/3D, serta pembacaan file audio & citra. |
| **02** | **Pembangkitan Sinyal** | Pembangkitan sinyal sinusoida, sinyal persegi (`square`), sekuen step, sekuen pulsa/impuls, serta konversi sinyal ke file `.wav`. |
| **03** | **Operasi Dasar Sinyal** | Penguatan/pelemahan amplitudo (skala dB), penjumlahan & perkalian dua sinyal, serta penambahan *Gaussian Noise* pada audio. |
| **04** | **Sampling dan Aliasing** | Pengujian Teorema Nyquist ($F_s \ge 2f_{max}$), fenomena *aliasing* frekuensi, serta efek perubahan *playback rate* pada audio. |
| **05** | **Operasi Konvolusi** | Konvolusi sinyal *unit step* dan sinus (`conv`), serta peredaman *noise* menggunakan filter *Raised Cosine* dan *moving average*. |
| **06** | **Analisa Domain Frekuensi** | Visualisasi Fenomena Gibbs pada deret Fourier sinyal persegi, analisis spektrum FFT sinyal komposit, dan spektrum vokal manusia. |
| **07** | **Transformasi Fourier Diskrit (DFT)** | Perhitungan DFT manual vs `fft()`, pengaruh jumlah sampel ($N$), teknik *Zero Padding*, dan skala magnitudo Desibel (dB). |
| **08** | **Korelasi Sinyal** | Implementasi fungsi *Auto-Correlation* manual & `xcorr()`, serta *Cross-Correlation* untuk mendeteksi kemiripan sinyal audio. |
| **09** | **Transformasi Laplace** | Pemodelan fungsi transfer $H(s)$ sistem analog (Rangkaian RLC Seri, *Cruise Control*, Pegas-Massa-Peredam) dan analisis *pole-zero*. |
| **10** | **Transformasi Z** | Diskritisasi sistem kontinyu ke diskrit menggunakan `c2d()` metode *Zero-Order Hold* (ZOH) dan analisis pengaruh waktu sampling ($T_s$). |
| **11** | **Filter FIR** | Perancangan filter *Low-Pass*, *High-Pass*, *Band-Pass*, dan *Band-Reject* fase linier menggunakan fungsi `fir2()`. |
| **12** | **Filter IIR** | Perancangan filter IIR metode prototipe analog **Butterworth** (`butter`) dan *Direct Design* **Yule-Walker** (`yulewalk`) untuk pemisahan frekuensi. |

---

## 🛠️ Prasyarat & Cara Menjalankan

1. **Software:** MATLAB (disarankan R2020a ke atas) atau **MATLAB Online**.
2. **Toolbox yang Dibutuhkan:**
   * *Signal Processing Toolbox* (untuk `butter`, `yulewalk`, `fir2`, `freqz`, `impz`, `xcorr`, `square`)
   * *Control System Toolbox* (untuk `tf`, `step`, `stepplot`, `c2d`, `tf2zp`)
3. **Langkah Menjalankan:**
   * Clone repositori ini atau unduh sebagai file `.zip`.
   * Buka MATLAB dan arahkan *Current Folder* ke direktori modul yang ingin dijalankan (misal: `P12_Filter_IIR`).
   * Buka file `.m` dan klik tombol **Run** (atau tekan `F5`).
   * *Catatan:* Untuk script yang memproses audio (Praktikum 3, 4, 5, 6, 8), pastikan file `.wav` / `.mp3` pendukung berada di folder yang sama dengan script.

---

## 👥 Penyusun

* **Muhammad Fatkhur Rohman**
* **Ahmad Nabil Bahroin**
* **Prodi:** Teknik Komputer 

---

### 4. Cara Membuat & Mengunggah Repo (Langkah Runtut untuk Pemula)

Sebagai pemula, cara paling aman dan anti-error adalah membuat repositori langsung dari browser, lalu mengunggah folder praktikumnya. Ikuti urutan berikut:

#### Langkah 1: Rapikan File Kode di Komputer/Laptop
1. Buat satu folder utama di laptopmu, misalnya bernama `Praktikum-Sinyal-dan-Sistem-MATLAB`.
2. Di dalamnya, buat subfolder untuk tiap praktikum (`P01_Operasi_Dasar_MATLAB`, `P02_Pembangkitan_Sinyal`, dst.) sesuai struktur di bagian 2.
3. Simpan kode-kode MATLAB dari laporanmu ke file berekstensi `.m` di dalam masing-masing folder tersebut (contoh: `butterworth_lpf.m`, `dft_manual.m`, `konvolusi_audio.m`). *Tip: Jangan gunakan spasi pada nama file `.m`, gunakan garis bawah `_`.*

#### Langkah 2: Buat Repositori Baru di GitHub
1. Buka [github.com](https://github.com) dan login ke akunmu (`faturoraturu`).
2. Klik ikon **`+`** di pojok kanan atas, lalu pilih **New repository**.
3. Isi **Repository name** dengan `Praktikum-Sinyal-dan-Sistem-MATLAB`.
4. Isi **Description** dengan deskripsi singkat dari bagian 1.
5. Pilih **Public** (agar bisa dilihat sebagai portofolio) dan centang kotak **Add a README file**.
6. Klik tombol hijau **Create repository**.

#### Langkah 3: Edit File `README.md`
1. Di halaman repositori yang baru jadi, klik ikon **pensil (Edit this file)** di pojok kanan kotak `README.md`.
2. Hapus teks bawaan yang ada, lalu **tempel (paste)** seluruh templat `README.md` dari bagian 3.
3. Klik tombol hijau **Commit changes...** di kanan atas, lalu klik **Commit changes** lagi pada jendela konfirmasi.

#### Langkah 4: Unggah Folder Kode MATLAB
1. Kembali ke halaman utama repositori (klik nama repositorimu di bagian atas).
2. Klik tombol **Add file** $\rightarrow$ pilih **Upload files**.
3. Buka File Explorer di laptopmu, blok semua folder praktikum (`P01` sampai `P12`) yang sudah kamu siapkan di Langkah 1, lalu **seret dan lepas (drag & drop)** ke area unggah di browser GitHub.
4. Tunggu hingga proses unggah seluruh file selesai.
5. Pada kolom *Commit changes* di bagian bawah, tulis pesan singkat misalnya: `Menambahkan kode praktikum 1 sampai 12`.
6. Klik **Commit changes**.

Jika nanti kamu ingin belajar cara mengunggah atau memperbarui kode lewat terminal menggunakan perintah `git` di VS Code atau Ubuntu, beri tahu saja agar saya pandu tahap berikutnya.
