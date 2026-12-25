# Analisis Pola Penjualan dan Kualitas Data Transaksi Supermarket Sales

> Project Exploratory Data Analysis (KMTI21133) | Prodi Teknik Informatika STT Terpadu Nurul Fikri  
> Semester Ganjil 2026/2027 | Kelompok 2 (Ajojing)

## 1. Tim dan Pembagian Peran

| Nama | NIM | Akun GitHub |
|------|-----|-------------|
| **Shafhan Farizi** | 0110223019 | `shafhan-farizi` |
| **Abdul Aziz Alfarizi** | 0110225057 | `abdulazizalfarizi56-tech` |
| **Ziqri Akbar Ashari** | 0110225120 | `ziqrii09` |
| **Muhammad Rijal Jiddan** | 0110221246 | `RijalJiddan` |

### Pembagian Peran per Milestone

Sesuai ketentuan pada Panduan Project Kelompok EDA, peran setiap anggota digilir di tiap milestone agar semua anggota memahami alur pekerjaan dari awal sampai akhir (sekaligus persiapan *oral defense* di Pertemuan 16):

| Milestone | Koordinator | Data Engineer | Analis | Penulis / Visual |
|-----------|-------------|---------------|--------|------------------|
| **M1** (Pertemuan 3) | Shafhan Farizi | Abdul Aziz Alfarizi | Ziqri Akbar Ashari | Muhammad Rijal Jiddan |
| **M2** (Pertemuan 5) | Abdul Aziz Alfarizi | Ziqri Akbar Ashari | Muhammad Rijal Jiddan | Shafhan Farizi |
| **M3** (Pertemuan 8 / UTS) | Ziqri Akbar Ashari | Muhammad Rijal Jiddan | Shafhan Farizi | Abdul Aziz Alfarizi |
| **M4** (Pertemuan 11) | Muhammad Rijal Jiddan | Shafhan Farizi | Abdul Aziz Alfarizi | Ziqri Akbar Ashari |
| **M5** (Pertemuan 16 / UAS) | Shafhan Farizi | Abdul Aziz Alfarizi | Ziqri Akbar Ashari | Muhammad Rijal Jiddan |

---

## 2. Latar Belakang

Data transaksi supermarket mencatat banyak informasi penting dalam kegiatan penjualan harian, mulai dari cabang, kategori produk, jumlah barang yang dibeli, harga satuan, metode pembayaran, waktu transaksi, hingga nilai kepuasan pelanggan (*rating*). Sebelum data tersebut dipakai untuk mengambil kesimpulan, kualitas datanya perlu diperiksa terlebih dahulu. Dalam praktiknya, data mentah sering mengandung masalah seperti baris ganda, penulisan kategori yang tidak seragam, format tanggal yang berbeda-beda, nilai yang tidak masuk akal (seperti jumlah barang nol atau negatif dan *rating* bernilai `-999`), serta sel kosong.

Melalui proyek mata kuliah *Exploratory Data Analysis* (EDA) ini, Kelompok Ajojing mengerjakan proses eksplorasi data secara bertahap mulai dari penentuan pertanyaan dan penanganan privasi data (M1), pemeriksaan kualitas serta pembersihan data (M2), analisis univariat dan multivariat (M3), perbandingan pengolahan data memakai Python dan KNIME (M4), hingga analisis lanjutan dan laporan akhir (M5).

Hasil dari proyek ini ditujukan bagi pengelola cabang supermarket agar dapat melihat lini produk mana yang paling banyak menyumbang pendapatan kotor, bagaimana perbandingan volume belanja menurut tipe pelanggan dan gender, bagaimana naik turunnya penjualan harian selama Januari sampai Maret 2019, serta metode pembayaran apa yang paling sering dipakai pelanggan.

---

## 3. Pertanyaan Analisis

Semua pertanyaan di bawah ini sudah dicek menggunakan Tiga Uji (Uji Kolom, Uji Bentuk Jawaban, dan Uji Tindak Lanjut):

### Pertanyaan Payung
> Bagaimana pola penjualan, sebaran pendapatan kotor, dan kondisi kualitas pencatatan transaksi pada dataset Supermarket Sales di cabang Alex, Cairo, dan Giza selama 1 Januari sampai 30 Maret 2019, serta apa manfaat temuannya bagi pengelolaan operasional cabang?

### Pertanyaan Turunan

1. **Lini produk (*Product line*) apa yang menghasilkan total pendapatan kotor (*gross income*) terbesar di cabang Alex, Cairo, dan Giza selama kuartal I 2019?**
   - **Kolom:** `Product line`, `gross income`, `Branch`, `Date`
   - **Bentuk jawaban:** Peringkat dan perbandingan total serta rata-rata `gross income` per kategori produk di tiap cabang.
   - **Tindak lanjut:** Membantu penentuan prioritas penataan rak dan persediaan barang di masing-masing cabang.

2. **Bagaimana perbandingan total dan sebaran jumlah barang yang dibeli (*Quantity*) antara pelanggan `Member` dan `Normal`, serta antara pelanggan `Female` dan `Male`?**
   - **Kolom:** `Quantity`, `Customer type`, `Gender`
   - **Bentuk jawaban:** Perbandingan total, rata-rata, median, dan sebaran `Quantity` pada tiap kelompok.
   - **Tindak lanjut:** Menjadi bahan pertimbangan dalam menyusun promo untuk pelanggan anggota maupun reguler.

3. **Bagaimana pergerakan total penjualan harian (*Sales*) di cabang Alex, Cairo, dan Giza sepanjang 1 Januari sampai 30 Maret 2019, dan apakah terlihat pola mingguan yang berulang?**
   - **Kolom:** `Date`, `Sales`, `Branch`
   - **Bentuk jawaban:** Grafik penjualan harian selama 89 hari, rata-rata bergerak 7 hari, perbandingan antar hari, serta uji pembanding acak.
   - **Tindak lanjut:** Membantu pengaturan jadwal kasir dan pengisian ulang stok menjelang hari dengan transaksi tinggi.

4. **Bagaimana proporsi penggunaan metode pembayaran (`Cash`, `Credit card`, `Ewallet`), dan apakah nilai penjualan (`Sales`) berbeda antar metode pembayaran?**
   - **Kolom:** `Payment`, `Sales`
   - **Bentuk jawaban:** Persentase pemakaian tiap metode pembayaran dan perbandingan sebaran `Sales`.
   - **Tindak lanjut:** Menjadi dasar evaluasi kerja sama pembayaran digital dan kesiapan uang tunai di kasir.

---

## 4. Data dan Provenans

| Butir | Keterangan |
|---|---|
| **Nama dataset** | Supermarket Sales (versi kotor simulasi: `SuperMarket_Analysis_simulated_dirty.csv`) |
| **Sumber** | Kaggle, kontributor Fares Ashraf ([kaggle.com/datasets/faresashraf1001/supermarket-sales](https://www.kaggle.com/datasets/faresashraf1001/supermarket-sales)) |
| **Lisensi** | Apache 2.0 (bukti terdokumentasi di `reports/M1_Bukti_Lisensi_Ajojing_0110223019.pdf`) |
| **Periode data** | 1 Januari 2019 sampai 30 Maret 2019 (89 hari penuh, kuartal I 2019) |
| **Ukuran data mentah** | 1.008 baris x 17 kolom (`data/raw/SuperMarket_Analysis_simulated_dirty.csv`) |
| **Ukuran data bersih M2** | 1.000 baris x 21 kolom (`data/processed/supermarket_clean_m2.csv`) |
| **Tanggal pengambilan** | Kamis, 1 Oktober 2026 (pengotoran data dilakukan 25 November 2026 mengikuti arahan Panduan Proyek hal. 4 karena data awal sudah bersih sehingga perlu dikotorkan agar ada proses pembersihan yang nyata) |
| **Kalimat sitasi** | *Data sekunder mengenai transaksi penjualan ritel yang dianalisis dalam laporan ini bersumber dari dataset publik "Supermarket Sales" yang diunggah oleh Fares Ashraf di platform Kaggle dengan lisensi Apache 2.0, lalu diberi pengotoran data secara terkontrol untuk keperluan praktikum pembersihan data mata kuliah EDA.* |

Kamus data lengkap dapat dilihat di [`data_dictionary.md`](data_dictionary.md).

Penerapan pemeriksaan awal pada dataset calon proyek tim (`data/raw/SuperMarket_Analysis_simulated_dirty.csv`):

1. **Berapa baris dan kolom? Apa satuan tiap barisnya (satu baris = satu apa)?**  
   **1.008 baris × 17 kolom** (terdiri dari **1.000 transaksi unik** dan **8 baris duplikat persis**). **Satu baris = satu faktur/transaksi penjualan di kasir** (`Invoice ID`) pada salah satu dari tiga cabang (`Alex`/Yangon, `Cairo`/Mandalay, atau `Giza`/Naypyitaw) selama periode **1 Januari – 30 Maret 2019** (89 hari penuh).

2. **Kolom mana yang numerik, kategorikal, dan tanggal?**  
   - **Numerik (8 kolom):** `Unit price`, `Quantity`, `Tax 5%`, `Sales`, `cogs`, `gross margin percentage`, `gross income`, dan `Rating`.
   - **Kategorikal (6 kolom) & pengenal transaksi (1 kolom):** `Branch`, `City`, `Customer type`, `Gender`, `Product line`, `Payment`, serta `Invoice ID` (pengenal nominal unik, bukan untuk dihitung).
   - **Tanggal & waktu (2 kolom):** `Date` dan `Time`.  
   *(Pada pembacaan awal pandas, `Unit price`, `Date`, dan `Time` masih terbaca sebagai teks/`object`/`str` karena simbol `$` dan campuran format.)*

3. **Kolom mana yang bermasalah (kosong, tipe salah, nilai tidak konsisten)?**  
   Total **81 titik masalah** pada berkas mentah:
   - **Kosong (10 sel di 6 kolom):** `City` (2 sel, keduanya cabang `Cairo`), `Payment` (2), `Quantity` (2), `Rating` (2), `Customer type` (1), dan `Time` (1).
   - **Tipe/format salah:** `Unit price` (8 sel diawali simbol `$`, terbaca teks), `Date` (campuran 988 baris `M/D/YYYY` dan 20 baris `DD-MM-YYYY`, terbaca teks), serta `Time` (1.007 teks).
   - **Nilai tidak konsisten (24 sel):** `Product line` terpecah menjadi 16 label dari seharusnya 6 (4 spasi tepi + 9 beda kapitalisasi = 13 sel) dan `Payment` terpecah menjadi 10 label dari seharusnya 3 (5 spasi tepi + 6 beda kapitalisasi = 11 sel).
   - **Nilai mustahil / *placeholder*:** `Rating` memuat 5 nilai sandi `-999` (di luar skala 0–10) dan `Quantity` memuat 6 nilai `<= 0` (`0, 0, 0, -1, -2, -3`) yang membuat `cogs = Unit price × Quantity` tidak cocok.
   - **Baris duplikat:** 8 baris duplikat persis pada seluruh 17 kolom (termasuk `Invoice ID`).
   - **Catatan redundansi:** `gross margin percentage` bernilai konstan (~4,7619%) dan `gross income` sama persis dengan `Tax 5%`.

4. **Apakah data ini cukup untuk menjawab pertanyaan analisis tim? Jika belum, apa yang kurang?**  
   **Cukup** untuk menjawab keempat pertanyaan analisis utama tim (P1–P4): `Product line`, `gross income`, dan `Branch` (P1); `Quantity`, `Customer type`, dan `Gender` (P2); `Date` dan `Sales` (P3); serta `Payment` dan `Sales` (P4). **Yang masih kurang / menjadi keterbatasan:**
   - Rentang waktu hanya **89 hari (1 kuartal)**, belum cukup untuk melihat pola musiman tahunan atau hari raya.
   - Belum ada harga pokok asli produk (margin tetap), jenis promo/diskon, lokasi rak, maupun profil demografi lebih rinci (usia/pendapatan).
   - Satuan mata uang tidak tertulis eksplisit di halaman sumber Kaggle sehingga diasumsikan USD mengikuti simbol `$`.
   - Tidak ada arsip nota asli untuk memastikan apakah 8 baris `Quantity` kosong/`<= 0` merupakan salah ketik kasir atau transaksi retur, dan data bersifat observasional (hanya asosiasi, bukan sebab-akibat).

### Penanganan Data Pribadi

| Kolom | Kategori Data Pribadi | Tindakan | Alasan |
|---|---|---|---|
| `Invoice ID` | Pengenal langsung (nomor transaksi) | **Hash (SHA-256, 12 karakter + salt)** | Supaya nomor faktur asli tidak muncul langsung pada berkas olahan, namun tiap baris tetap bisa dibedakan. |
| `Branch`, `City`, `Customer type`, `Gender` | Quasi-identifier | **Pertahankan (uji $k$-anonymity)** | Diperlukan langsung untuk menjawab pertanyaan analisis; hasil pengecekan $k$-anonymity menunjukkan $k = 62$ (memenuhi syarat $k \ge 5$ dan 0 grup berisi 1 orang). |
| `Date`, `Time` | Quasi-identifier waktu | **Pertahankan** | Diperlukan untuk analisis penjualan harian; tidak ada informasi identitas individu di dalam dataset ini. |
| 10 kolom transaksi lainnya | Bukan data pribadi | **Pertahankan** | Berisi data produk, harga, kuantitas, penjualan, metode bayar, dan rating. |

---

## 5. Struktur Repositori

```text
ajojing/
├── README.md                                         # Dokumentasi utama proyek dan pembagian peran
├── requirements.txt                                  # Daftar pustaka Python dan versinya
├── data_dictionary.md                                # Kamus data (tipe, skala, satuan, sumber, privasi)
├── cleaning_log.md                                   # Catatan langkah dan alasan pembersihan M2
├── AI_usage_log.md                                   # Catatan penggunaan AI generatif
├── cek_m2.py                                         # Skrip pemeriksa kelengkapan dasar M2
├── hasil_kunci.json                                  # Angka kunci proyek untuk verifikasi otomatis (cek_repro.py)
├── .gitignore                                        # Pengaturan file yang diabaikan Git
├── data/
│   ├── raw/
│   │   └── SuperMarket_Analysis_simulated_dirty.csv  # Dataset mentah tugas kelompok (tidak pernah diubah)
│   ├── processed/
│   │   ├── supermarket_clean_m2.csv                  # Hasil pembersihan Python M2 (1.000 baris x 21 kolom)
│   │   └── supermarket_clean_knime_m4.csv            # Hasil pembersihan KNIME P10/M4 (input notebook P11)
│   └── mandiri/                                      # Dataset tugas mandiri / kuis / workbook (P02-P05)
│       ├── kunjungan_perpustakaan_2025.csv           # P02 Kuis 1
│       ├── penjualan_umkm_2024.csv                   # P02 Praktikum
│       ├── peserta_pelatihan_umkm_2025.csv           # P03 Praktikum
│       ├── transaksi_koperasi_2025.csv               # P04 & P05 Workbook Mandiri
│       └── P05_nilai_sebenarnya.csv                  # P05 Workbook Mandiri (acuan evaluasi cleaning)
├── notebooks/
│   ├── 01_quality.ipynb                              # Pemeriksaan kualitas data (M2 / P04)
│   ├── 02_cleaning.ipynb                             # Pembersihan data dan validasi (M2 / P05)
│   ├── 03_univariate.ipynb                           # Analisis univariat (M3)
│   ├── 04_multivariate.ipynb                         # Analisis bivariat dan multivariat (M3)
│   ├── 05_advanced.ipynb                             # Regresi, deret waktu 89 hari, clustering & PCA (M5)
│   └── P11_Notebook_Pembanding_Supermarket.ipynb     # Notebook pembanding Python vs KNIME (M4 / P11)
├── knime/
│   └── M4_Workflow_Ajojing.knwf                      # Workflow KNIME tim (M4, path relatif knime.workflow.data)
└── reports/
    ├── M1_Ajojing_0110223019.pdf                     # Proposal proyek M1
    ├── M1_Bukti_Lisensi_Ajojing_0110223019.pdf       # Bukti sumber dan lisensi dataset
    ├── data_quality_report.docx                      # Laporan M2 (Word, dicek cek_m2.py)
    ├── data_quality_report.pdf                       # Laporan M2 (PDF)
    ├── M4_Perbandingan_Python_KNIME_Ajojing.pdf      # Laporan perbandingan Python vs KNIME (M4)
    ├── M4_python_reference_metrics.csv               # Metrik acuan Python untuk workflow KNIME
    ├── M5_Laporan_Akhir_Ajojing.pdf                  # Laporan Akhir EDA (M5, 12-20 halaman)
    ├── M5_Slide_Presentasi_Ajojing.pdf               # Slide Presentasi Akhir (M5)
    ├── profil_kualitas_data.csv                      # Ringkasan temuan dari 01_quality.ipynb
    └── figures/                                      # Seluruh grafik PNG M2, M3, M4, dan M5
```

---

## 6. Cara Menjalankan di Lokal

```bash
git clone https://github.com/shafhan-farizi/ajojing.git
cd ajojing

python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
# source .venv/bin/activate

pip install -r requirements.txt
```

Jika ingin menggunakan *salt* rahasia sendiri saat menjalankan `02_cleaning.ipynb`, atur variabel lingkungan terlebih dahulu sebelum membuka Jupyter:

```powershell
$env:GARAM_TIM = "rahasia-tim-ajojing-2026"
```

Jalankan kelima notebook secara berurutan dengan **Kernel -> Restart & Run All**:
1. `notebooks/01_quality.ipynb` untuk mengecek kualitas data mentah dan membuat `reports/profil_kualitas_data.csv`.
2. `notebooks/02_cleaning.ipynb` untuk membersihkan data dan menghasilkan `data/processed/supermarket_clean_m2.csv` beserta grafik dampak pembersihan.
3. `notebooks/03_univariate.ipynb` untuk analisis univariat numerik, pemeriksaan outlier, dan sebaran kategori.
4. `notebooks/04_multivariate.ipynb` untuk heatmap korelasi Pearson/Spearman, scatter plot, crosstab + Cramér's V, faceting cabang, cek variabel perancu, dan jawaban Pertanyaan 1, 2, dan 4.
5. `notebooks/05_advanced.ipynb` untuk regresi eksploratif beserta analisis residual, deret waktu harian 89 hari + rata-rata bergerak 7 hari + uji permutasi 2.000 acakan (Pertanyaan 3), clustering K-Means, dan PCA.
6. Jalankan pemeriksa kelengkapan M2 dari folder utama repositori:
   ```bash
   python cek_m2.py
   ```
7. Untuk **Workflow KNIME (M4)**: impor dan buka `knime/M4_Workflow_Ajojing.knwf` di KNIME Analytics Platform (versi 5.12.0), lalu jalankan *Execute All* (seluruh jalur berkas memakai path relatif `knime.workflow.data`, sehingga CSV input/output dan folder grafik tersimpan di area `data/` internal workflow dan ikut terbawa di dalam berkas `.knwf`).

---

## 7. Keterbatasan Saat Ini

- Dataset sumber awal di Kaggle sudah bersih, sehingga tim memakai versi kotor simulasi (`SuperMarket_Analysis_simulated_dirty.csv`) agar proses diagnosis dan pembersihan benar-benar berjalan sesuai ketentuan tugas. Artinya, anomali yang ditemukan adalah hasil simulasi dan bukan kesalahan sistem kasir asli.
- Terdapat 8 baris dengan `Quantity` kosong atau bernilai `<= 0` yang tetap dibiarkan `NaN` dan diberi penanda `quantity_bermasalah` tanpa mengubah kolom `Sales` atau `cogs`. Pada tahap analisis berikutnya, perhitungan akan dicek ulang dengan dan tanpa 8 baris tersebut.
- Sebanyak 7 nilai `Rating`, 2 `Payment`, 1 `Customer type`, dan 1 `Time` tetap dibiarkan kosong (`NaN`) karena tidak ada catatan asli untuk memastikan nilainya.

---

## 8. Catatan Lainnya

- Kamus data lengkap: [`data_dictionary.md`](data_dictionary.md)
- Catatan pembersihan data: [`cleaning_log.md`](cleaning_log.md)
- Catatan penggunaan AI: [`AI_usage_log.md`](AI_usage_log.md)
