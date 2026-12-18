# GambutGuard — Aldianor
Konsep NIM akhir 2: Simulator Bagaimana Jika. Aplikasi statis HTML/CSS/JavaScript, tanpa backend. Dataset asli dosen disertakan.
## Identitas Mahasiswa

| Keterangan | Identitas |
|---|---|
| Nama | Aldianor |
| NIM | H243600282 |
| Kelas | TRPL 5A |
| Semester | 5 |
| Program Studi | D4 Teknologi Rekayasa Perangkat Lunak |
| Perguruan Tinggi | Politeknik Pertanian Negeri Samarinda |
| Mata Kuliah | Sistem Informasi Kehutanan |

## Live Demo

- [Website GambutGuard](https://gambutguard.vercel.app)
- [Source Code GitHub](https://github.com/aldimty123-hash/GambutGuard)

## Menjalankan
Buka folder di VS Code, pasang Live Server, klik kanan index.html > Open with Live Server. Alternatif: `python -m http.server 8000` lalu buka http://localhost:8000.

## Deploy
Unggah isi folder ke repositori GitHub publik, import di Vercel, pilih framework Other, tanpa build command, deploy.

## Metode dan keterbatasan
Interpolasi linier dan rata-rata bergerak tujuh hari, evaluasi RMSE dengan masking acak 10% berseed tetap. Regresi linier 14 titik untuk proyeksi empat langkah. WT >= -0.2 rendah; >= -0.4 sedang; >= -0.6 tinggi; sisanya ekstrem. Rf < 0.01 menaikkan satu kelas (maksimum ekstrem). Satuan hujan tidak ditentukan pada CSV. Aturan tambahan bersifat asumsi, bukan peringatan resmi. Lihat bagian metodologi pada aplikasi untuk sumber dan penjelasan lengkap.

## Dokumentasi Aplikasi

### 1. Dashboard GambutGuard
![Dashboard](screenshots/dashboard.png)

### 2. Simulasi Risiko Rendah
![Risiko Rendah](screenshots/risiko-rendah.png)

### 3. Simulasi Risiko Sedang
![Risiko Sedang](screenshots/risiko-sedang.png)

### 4. Simulasi Risiko Tinggi
![Risiko Tinggi](screenshots/risiko-tinggi.png)

### 5. Simulasi Risiko Ekstrem
![Risiko Ekstrem](screenshots/risiko-ekstrem.png)

### 6. Imputasi Interpolasi Linier
![Imputasi](screenshots/imputasi.png)

### 7. Imputasi Rata-rata Bergerak
![Rata-rata Bergerak](screenshots/imputasi-rata-rata.png)

### 8. Imputasi Suhu
![Suhu](screenshots/imputasi-suhu.png)

### 9. Imputasi Kelembapan Tanah
![Kelembapan](screenshots/imputasi-kelembapan.png)

### 10. Imputasi Curah Hujan
![Curah Hujan](screenshots/imputasi-curah-hujan.png)

### 11. Evaluasi RMSE
![Evaluasi](screenshots/evaluasi.png)

### 12. Proyeksi Muka Air Tanah
![Proyeksi](screenshots/proyeksi.png)

### 13. Metodologi
![Metodologi](screenshots/metodologi.png)

### 14. Tampilan Mobile
![Mobile](screenshots/tampilan-mobile.png)

## Ringkasan hasil evaluasi
| Variabel | RMSE linier | RMSE rata-rata bergerak |
|---|---:|---:|
| Suhu | 1.6623 | 1.7426 |
| Muka air tanah | 0.0163 | 0.0401 |
| Kelembapan tanah | 1.5768 | 2.1522 |
| Curah hujan | 0.0109 | 0.0115 |

Interpolasi linier terbaik pada keempat variabel untuk pembagian uji ini. Dataset memiliki 192 pengamatan dan 10 nilai kosong. Hasil bergantung pada titik uji dan tidak membuktikan akurasi prediksi kebakaran.

## Sumber
Dataset dan soal UAS dosen (2026); Mahdiyasa et al. (2025), https://doi.org/10.1016/j.ecoinf.2025.103532; Syam’ani (2025), Pemrosesan Citra Penginderaan Jauh Berbasis Python dan Google Earth Engine, Vol. 1; PP No. 57 Tahun 2016 sebagaimana dirujuk soal. Tanpa pustaka eksternal.
