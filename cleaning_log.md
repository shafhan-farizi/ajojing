# Cleaning Log (Kelompok Ajojing)

**Tim:** Kelompok 2 (Ajojing)  
**Dataset mentah:** `data/raw/SuperMarket_Analysis_simulated_dirty.csv`  
**Dataset bersih:** `data/processed/supermarket_clean_m2.csv`  
**Baris mentah:** 1.008 -> **baris bersih:** 1.000 (berkurang 8 baris duplikat persis)  
**Terakhir diperbarui:** 14 Desember 2026

---

## Urutan Langkah Pembersihan

Urutan di bawah ini sama persis dengan fungsi `clean_supermarket_data()` pada `notebooks/02_cleaning.ipynb` dan mengikuti urutan pembersihan dari materi Pertemuan 5 (perbaiki tipe data, buang spasi, ubah placeholder, seragamkan kategori, hapus duplikat, tangani nilai mustahil, tangani nilai kosong, buat kolom turunan, lalu pseudonimisasi ID).

| # | Langkah | Kolom | Baris terdampak | Keputusan | Alasan |
|---:|---|---|---|---|---|
| 1 | Perbaiki tipe data | `Unit price`, `Date`, `Time`, `Quantity`, `Rating` | 8 sel `Unit price` bertanda `$`; 20 baris `Date` format `DD-MM-YYYY` (988 baris `M/D/YYYY`); 1.007 teks `Time`; 0 gagal konversi baru | Buang simbol `$` lalu ubah ke `float64`; pisahkan dua pola `Date` (`-` dan `/`) lalu konversi terpisah; rapikan `Time` ke format `%H:%M:%S` | Selama `Unit price` masih berupa teks, perhitungan angka dan cek konsistensi `cogs` tidak bisa dijalankan. Dua format `Date` juga wajib dipisahkan karena konversi tunggal akan membuat hari dan bulan tertukar secara diam-diam pada tanggal 1 sampai 12. Pilihan membuang 28 baris yang formatnya beda tidak diambil karena transaksinya tetap sah. |
| 2 | Buang spasi pada teks | `Invoice ID`, `Branch`, `City`, `Customer type`, `Gender`, `Product line`, `Payment` | 10 sel memiliki spasi di awal atau akhir teks (`Product line` dan `Payment`) | Jalankan `str.strip()` pada semua sel teks yang tidak kosong | Spasi di tepi teks membuat kategori yang sama terbaca berbeda (contohnya `'Cash'` dan `' Cash '`), sehingga merusak hasil `groupby()` dan pengecekan duplikat. Membiarkan spasi tidak dipilih karena pasti mengacaukan hitungan per kategori. |
| 3 | Placeholder menjadi kosong | `Rating` (dan pengecekan 7 kolom teks) | 5 baris `Rating == -999`; 0 placeholder teks | Ubah nilai `Rating == -999` menjadi `NaN` | Angka `-999` adalah nilai sandi di luar skala 0 sampai 10. Jika tidak dibersihkan, rata-rata `Rating` turun jauh dari **6,97** menjadi **1,97** dan simpangan bakunya melonjak dari **1,72** menjadi **70,80**. Pilihan mengganti `-999` dengan rata-rata atau median tidak diambil karena akan memunculkan angka penilaian yang tidak berasal dari pelanggan. |
| 4 | Seragamkan kategori | `Product line`, `Payment` | 14 sel beda huruf besar-kecil (total 24 sel bersama spasi tepi): `Product line` 16 jadi 6, `Payment` 10 jadi 3 | Samakan penulisan memakai peta kategori baku `PETA_PRODUCT_LINE` dan `PETA_PAYMENT` | Beda huruf besar-kecil memecah 6 lini produk menjadi 16 nama dan 3 metode bayar menjadi 10 nama. Kami memilih peta eksplisit dibanding langsung memakai `str.title()` karena `str.title()` mengubah penulisan asli seperti `'Food and beverages'` menjadi `'Food And Beverages'`. |
| 5 | Tangani duplikat | Seluruh kolom dan `Invoice ID` | 8 baris duplikat persis dibuang (`1.008` menjadi `1.000`) | Hapus baris yang seluruh isinya sama dengan `drop_duplicates()` dan simpan kemunculan pertama | Langkah ini dilakukan setelah teks diseragamkan agar baris yang tadinya hanya beda huruf bisa terdeteksi sebagai duplikat persis. Jika dibiarkan, total penjualan dan pendapatan kotor akan terhitung ganda. Mempertahankan baris ganda tidak dipilih karena seluruh 17 kolom dan `Invoice ID`-nya sama persis. |
| 6 | Tangani nilai mustahil | `Quantity` | 6 baris `Quantity <= 0` (`0, -1, -2, -3`) diubah ke `NaN` (plus 2 baris kosong awal ikut ditandai) | Kosongkan nilai `Quantity <= 0`, tandai 8 baris di kolom `quantity_bermasalah`, dan tidak menimpa `cogs` maupun `Sales` | Jumlah barang yang dibeli tidak mungkin nol atau negatif pada transaksi biasa. Mengikuti pohon keputusan Pertemuan 5, nilai dijadikan kosong karena belum bisa dipastikan apakah ini salah ketik kasir atau retur. Pilihan menghapus 6 baris tidak diambil agar data cabang, produk, dan rating di baris tersebut tidak hilang; pilihan mengisi median lalu menghitung ulang `Sales` juga tidak diambil karena akan mengubah angka penjualan tanpa sumber resmi. |
| 7 | Tangani nilai kosong | `City` (dipulihkan), `Quantity`, `Rating`, `Payment`, `Customer type`, `Time` | 2 sel `City` dipulihkan (`Cairo` ke `Mandalay`); 19 sel kosong dibiarkan `NaN` (`Quantity`: 8, `Rating`: 7, `Payment`: 2, `Customer type`: 1, `Time`: 1) | Pulihkan 2 sel `City` kosong lewat peta `PETA_BRANCH_CITY`; biarkan 19 sel kosong lainnya tetap `NaN` | Pada 998 baris lain, pasangan `Branch` dan `City` selalu tetap 1-ke-1 (`Alex` di `Yangon`, `Cairo` di `Mandalay`, `Giza` di `Naypyitaw`), jadi 2 baris `Cairo` yang kotanya kosong pasti `Mandalay`. Untuk 5 kolom lain, bagian yang kosong di bawah 1% dan tidak ada rujukan asli; membiarkannya kosong lebih jujur daripada mengisi angka tebakan yang bisa menyempitkan sebaran data. |
| 8 | Buat kolom turunan | `year_month`, `quantity_bermasalah`, `cogs_seharusnya`, `selisih_cogs` | 1.000 baris (`cogs_seharusnya` dan `selisih_cogs` terisi 992 baris, kosong 8 baris) | Tambahkan 4 kolom bantu untuk agregasi bulanan dan pengecekan konsistensi `cogs` | `year_month` dipakai untuk ringkasan tren per bulan (`2019-01` sampai `2019-03`), sedangkan `quantity_bermasalah` dan `selisih_cogs` membantu uji perbandingan hasil analisis dengan dan tanpa 8 baris bermasalah di tahap M3 dan M5. |
| 9 | Pseudonimisasi pengenal | `Invoice ID` | 1.000 nomor faktur unik | Hash SHA-256 sepanjang 12 karakter dengan salt dari variabel lingkungan `GARAM_TIM` | Supaya nomor faktur asli tidak langsung tampil pada data olahan, tetapi keunikan 1.000 baris tetap terjaga. Nilai salt produksi tidak ditulis langsung di kode. Pilihan menghapus kolom `Invoice ID` tidak diambil karena tetap dibutuhkan untuk mengecek keunikan transaksi. |

---

## Peta Keputusan Manual

Daftar penyeragaman teks dan pemulihan nilai di bawah ini disusun berdasarkan label baku yang paling dominan di dataset sumber:

| Kolom | Nilai Asal | Diubah Menjadi | Dasar Keputusan |
|---|---|---|---|
| `Product line` | `' Electronic accessories '`, `'electronic accessories'`, `'ELECTRONIC ACCESSORIES'` | `'Electronic accessories'` | Spasi tepi dan beda kapitalisasi dari label baku (166 baris) |
| `Product line` | `'FASHION ACCESSORIES'` | `'Fashion accessories'` | Beda kapitalisasi dari label baku (178 baris) |
| `Product line` | `' Food and beverages '` | `'Food and beverages'` | Spasi tepi dari label baku (173 baris) |
| `Product line` | `'HEALTH AND BEAUTY'` | `'Health and beauty'` | Beda kapitalisasi dari label baku (154 baris) |
| `Product line` | `' Home and lifestyle '`, `'home and lifestyle'` | `'Home and lifestyle'` | Spasi tepi dan huruf kecil dari label baku (158 baris) |
| `Product line` | `' Sports and travel '`, `'sports and travel'` | `'Sports and travel'` | Spasi tepi dan huruf kecil dari label baku (166 baris) |
| `Payment` | `' Cash '`, `'CASH'`, `'cash'` | `'Cash'` | Spasi tepi dan beda kapitalisasi dari label baku (341 baris) |
| `Payment` | `' Credit card '`, `'CREDIT CARD'` | `'Credit card'` | Spasi tepi dan beda kapitalisasi dari label baku (311 baris) |
| `Payment` | `' Ewallet '`, `'EWALLET'` | `'Ewallet'` | Spasi tepi dan beda kapitalisasi dari label baku (343 baris) |
| `City` | `NaN` (pada `Branch == 'Cairo'`, 2 baris) | `'Mandalay'` | Hubungan tetap 1-ke-1 antara `Branch` dan `City` pada 998 baris lain |

---

## Yang Sengaja TIDAK Diubah

| Masalah | Mengapa Dibiarkan | Akibat bagi Analisis |
|---|---|---|
| 8 baris `Quantity` kosong atau `<= 0` sementara `cogs` dan `Sales` tetap terisi | Jika dicek, hasil `cogs / Unit price` memang menghasilkan bilangan bulat (`1` sampai `6`) yang cocok dengan `Tax 5%` dan `Sales`. Namun tanpa konfirmasi dari pemilik data, kami memilih tidak menimpa nilai secara sepihak dan cukup menandainya. | Kolom `Quantity` kosong pada 8 baris (0,8%), sedangkan `cogs` dan `Sales` tetap utuh. Pada M3 dan M5, analisis terkait akan dijalankan dua kali (dengan dan tanpa baris `quantity_bermasalah == True`) untuk melihat apakah kesimpulannya berubah. |
| 7 baris `Rating` kosong (2 kosong awal + 5 dari `-999`), 2 `Payment` kosong, 1 `Customer type` kosong, dan 1 `Time` kosong | Jumlahnya sangat kecil (0,1% sampai 0,7%) dan tidak ada acuan pasti untuk mengisinya. Imputasi rata-rata atau modus justru akan mengecilkan variasi data secara buatan. | Jumlah data valid ($n$) sedikit berbeda antar kolom (misalnya `Rating` punya $n = 993$, sedangkan `Sales` punya $n = 1.000$). Setiap hitungan korelasi nantinya wajib menyebutkan nilai $n$ setelah `dropna()`. |
| Nilai `gross margin percentage` selalu sama (`4,761904762%`) | Memang berasal dari aturan perhitungan pajak tetap 5% terhadap `cogs` pada dataset ini, sehingga tidak ada alasan untuk diubah. | Karena simpangan bakunya nol, kolom ini tidak dipakai dalam analisis korelasi, clustering, ataupun PCA. |

---

## Pertanyaan yang Belum Terjawab

- [ ] Untuk konsistensi sampai M5, apakah log injeksi 81 anomali dari pengotoran simulasi perlu dilampirkan juga di laporan akhir sebagai bagian dari riwayat data?
- [ ] Jika kasus 8 baris `quantity_bermasalah` terjadi pada data toko sungguhan, apakah penyebabnya salah ketik di kasir atau transaksi pengembalian barang (*retur*)?
- [ ] Satuan mata uang tidak ditulis secara eksplisit di halaman sumber Kaggle, sehingga asumsi USD (`$`) perlu selalu dicantumkan di bagian keterbatasan laporan.

---

## Dampak Keseluruhan

| Ukuran | Sebelum | Sesudah | Catatan |
|---|---:|---:|---|
| Jumlah baris | 1.008 | 1.000 | 8 baris duplikat persis dibuang (-0,79%). |
| Jumlah kolom | 17 | 21 | Bertambah 4 kolom (`year_month`, `quantity_bermasalah`, `cogs_seharusnya`, `selisih_cogs`). |
| Total sel kosong (17 kolom awal) | 10 | 19 | Bertambah 9 sel karena 5 `Rating = -999` dan 6 `Quantity <= 0` diubah menjadi `NaN`, dikurangi 2 `City` yang pulih. Bertambahnya nilai kosong di sini justru menandakan nilai rusak sudah tidak menyamar lagi. |
| Baris duplikat persis | 8 | 0 | Seluruh baris ganda sudah dibersihkan. |
| Kategori unik `Product line` | 16 | 6 | Spasi tepi dan beda huruf sudah diseragamkan. |
| Kategori unik `Payment` | 10 | 3 | Spasi tepi dan beda huruf sudah diseragamkan. |
| `Unit price` bertanda `$` | 8 | 0 | Seluruh 1.000 baris sudah bertipe `float64`. |
| Rata-rata `Rating` (simpangan baku) | 1,9690 (70,7998) | 6,9742 (1,7203) | Pengaruh 5 angka `-999` hilang sepenuhnya ($n = 993$). |
| Rata-rata `Quantity` (min) | 5,4791 (-3,0) | 5,5222 (1,0) | 6 nilai mustahil `<= 0` sudah dikeluarkan dari sebaran ($n = 992$). |
| ID transaksi unik | 1.000 | 1.000 | Tetap unik setelah di-hash 12 karakter ($k$-anonymity = 62). |

---

## Reproduktibilitas

- [x] Notebook `notebooks/02_cleaning.ipynb` berjalan dari awal sampai akhir setelah **Kernel -> Restart & Run All** tanpa error.
- [x] Seluruh langkah pembersihan dibungkus dalam satu fungsi `clean_supermarket_data()`.
- [x] `data/raw/SuperMarket_Analysis_simulated_dirty.csv` tidak diubah sama sekali.
- [x] Hasil pembersihan tersimpan di `data/processed/supermarket_clean_m2.csv`.
- [x] `python cek_m2.py` berjalan dengan status **LULUS** tanpa error maupun peringatan.
