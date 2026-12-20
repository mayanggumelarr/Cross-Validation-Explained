# Cross Validation untuk Pemula

Materi belajar singkat tentang **Cross Validation**: kenapa kita butuh metode ini dan tidak cukup hanya mengandalkan satu kali Train Test Split.

Dibuat untuk MLPrends, pemula yang baru mulai belajar Machine Learning.

## Ide Utama

Kalau kita membagi data 80:20 satu kali lalu mendapat akurasi 95%, apakah modelnya pasti bagus? Belum tentu. Kalau cara membagi datanya diubah, hasilnya bisa berbeda.

Cross Validation membagi data menjadi **K lipatan (fold)**. Model dilatih dan divalidasi sebanyak K kali, dan setiap kali giliran satu fold menjadi data validasi. Performa akhir adalah **rata-rata dari semua fold**, ditambah standar deviasi untuk melihat seberapa stabil modelnya.

## Isi Repo

```
.
|-- README.md
|-- materi/
|   `-- Materi_Cross_Validation.pdf
`-- latihan/
    `-- Bank_Soal_Cross_Validation.ipynb
```

| File | Isi |
|---|---|
| `materi/Materi_Cross_Validation.pdf` | Materi bacaan 3 halaman: masalah Train Test Split, cara kerja K-Fold, jenis-jenis CV, kesalahan umum |
| `latihan/Bank_Soal_Cross_Validation.ipynb` | Bank soal: 7 soal konsep, 2 studi kasus (8 soal klasifikasi dan 7 soal regresi), lengkap dengan kunci jawaban dan dataset |

## Cara Memakai

1. Baca dulu PDF di folder `materi`.
2. Buka notebook di Google Colab. Ada dua cara:
   - Buka Colab, pilih **File > Open notebook > GitHub**, lalu tempel link repo ini.
   - Atau unduh file `.ipynb`, lalu unggah lewat **File > Upload notebook**.
3. Jalankan sel dari atas ke bawah.
4. Setiap soal punya sel `KERJAKAN DI SINI`. Coba jawab sendiri dulu, baru jalankan sel kunci jawabannya.

Tidak perlu mengunduh dataset. Dua dataset sudah tertanam di dalam notebook.

## Studi Kasus dan Dataset

**1. Pelanggan berhenti langganan (klasifikasi)**

200 pelanggan aplikasi streaming. Target: `churn` (1 = berhenti, 0 = bertahan). Sekitar 26% pelanggan churn, jadi kelasnya agak tidak seimbang.

| Kolom | Arti |
|---|---|
| `lama_langganan_bulan` | Sudah berlangganan berapa bulan |
| `jam_nonton_per_minggu` | Rata-rata jam menonton per minggu |
| `jumlah_keluhan` | Jumlah keluhan yang pernah dikirim |
| `biaya_bulanan_ribu` | Biaya paket per bulan (ribu rupiah) |
| `usia` | Usia pelanggan |
| `churn` | Target |

**2. Prediksi harga rumah (regresi)**

180 rumah di sekitar stasiun KRL. Target: `harga_juta`.

| Kolom | Arti |
|---|---|
| `luas_tanah_m2` | Luas tanah (meter persegi) |
| `luas_bangunan_m2` | Luas bangunan (meter persegi) |
| `kamar_tidur` | Jumlah kamar tidur |
| `jarak_stasiun_km` | Jarak ke stasiun terdekat (km) |
| `umur_bangunan_tahun` | Umur bangunan (tahun) |
| `harga_juta` | Target, dalam juta rupiah |

Catatan: kedua dataset adalah **data buatan (sintetis)** yang dibuat khusus untuk latihan. Datanya tidak berasal dari perusahaan atau transaksi nyata, jadi jangan dipakai untuk mengambil keputusan di dunia nyata.

## Yang Akan Kamu Latih

- Melihat sendiri bahwa akurasi berubah-ubah jika cara split diubah
- Memakai `cross_val_score` dan `cross_validate`
- Memakai `KFold` dan `StratifiedKFold`
- Membandingkan beberapa model dengan adil
- Menghindari data leakage dengan `Pipeline`
- Memilih nilai K dan mencari pengaturan terbaik dengan `GridSearchCV`
- Membuat model final setelah proses validasi selesai

## Kebutuhan

Kalau memakai Google Colab, semuanya sudah tersedia. Kalau dijalankan di komputer sendiri:

- Python 3.9 atau lebih baru
- `numpy`, `pandas`, `matplotlib`, `scikit-learn`

```
pip install numpy pandas matplotlib scikit-learn jupyter
```

## Lanjut Belajar

Sesudah paham Cross Validation, topik yang pas untuk dipelajari berikutnya:

- Data leakage dan `Pipeline`
- `GridSearchCV` dan `RandomizedSearchCV`
- Metrik evaluasi: precision, recall, F1, ROC-AUC
- `TimeSeriesSplit` untuk data berurutan waktu

Selamat belajar MLPrends!
