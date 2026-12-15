# Kamus Data Supermarket Sales (Kelompok Ajojing)

- **Sumber data:** Kaggle, Fares Ashraf ([https://www.kaggle.com/datasets/faresashraf1001/supermarket-sales](https://www.kaggle.com/datasets/faresashraf1001/supermarket-sales))
- **Lisensi:** Apache 2.0 (dokumen bukti di [`reports/M1_Bukti_Lisensi_Ajojing_0110223019.pdf`](reports/M1_Bukti_Lisensi_Ajojing_0110223019.pdf))
- **Berkas mentah utama:** `data/raw/SuperMarket_Analysis_simulated_dirty.csv`
- **Ukuran data mentah:** 1.008 baris x 17 kolom (memuat 8 baris duplikat hasil pengotoran simulasi)
- **Ukuran data bersih (M2):** 1.000 baris x 21 kolom (`data/processed/supermarket_clean_m2.csv`, bertambah 4 kolom turunan)
- **Tanggal unduh:** 1 Oktober 2026 (pengotoran simulasi diterapkan 25 November 2026 sesuai ketentuan Panduan Proyek hal. 4)

---

## 1. Daftar Variabel (17 Kolom Mentah)

Kolom **Tipe Seharusnya** diisi dengan tipe data yang semestinya dipakai saat analisis, bukan tipe yang terbaca otomatis oleh pandas sebelum data dibersihkan.

| No | Nama Kolom | Tipe Seharusnya | Skala Pengukuran | Satuan | Deskripsi | Nilai yang Mungkin / Rentang | Data Pribadi? | Tindakan Penanganan | Sumber |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | `Invoice ID` | string | Nominal | kode faktur | Nomor unik untuk membedakan setiap transaksi penjualan di kasir. | Format `XXX-XX-XXXX` (1.000 nilai unik sesudah duplikat dibuang) | **langsung** (pengenal transaksi) | **Hash** (SHA-256, 12 karakter + salt) | Sistem POS / Kaggle Supermarket Sales |
| 2 | `Branch` | category | Nominal | kode cabang | Nama cabang supermarket tempat transaksi dilakukan. | `Alex`, `Cairo`, `Giza` (3 kategori) | **tidak langsung** (*quasi-identifier*) | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 3 | `City` | category | Nominal | nama kota | Kota tempat cabang berada (berpasangan tetap 1-ke-1 dengan `Branch`: `Alex` ke `Yangon`, `Cairo` ke `Mandalay`, `Giza` ke `Naypyitaw`). | `Yangon`, `Mandalay`, `Naypyitaw` (2 sel kosong di data mentah) | **tidak langsung** (*quasi-identifier*) | **Pertahankan** (2 sel kosong dipulihkan lewat `Branch`) | Sistem POS / Kaggle Supermarket Sales |
| 4 | `Customer type` | category | Nominal | status anggota | Status keanggotaan pembeli saat melakukan transaksi. | `Member`, `Normal` (1 sel kosong di data mentah) | **tidak langsung** (*quasi-identifier*) | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 5 | `Gender` | category | Nominal | jenis kelamin | Jenis kelamin pelanggan yang tercatat pada transaksi. | `Female`, `Male` | **tidak langsung** (*quasi-identifier*) | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 6 | `Product line` | category | Nominal | kategori produk | Kelompok kategori barang yang dibeli pelanggan. | 6 kategori baku: `Electronic accessories`, `Fashion accessories`, `Food and beverages`, `Health and beauty`, `Home and lifestyle`, `Sports and travel` *(di data mentah terpecah menjadi 16 variasi spasi dan huruf)* | **tidak** | **Pertahankan** (rapikan spasi dan huruf) | Sistem POS / Kaggle Supermarket Sales |
| 7 | `Unit price` | float64 | Rasio | USD ($) | Harga satuan produk sebelum pajak. | `10.08` sampai `99.96` *(di data mentah terbaca `object` karena 8 sel memakai awalan `$`)* | **tidak** | **Pertahankan** (buang `$`, ubah ke float) | Sistem POS / Kaggle Supermarket Sales |
| 8 | `Quantity` | float64 / Int64 (nullable) | Rasio | unit barang | Jumlah unit produk yang dibeli dalam satu faktur. | Bilangan bulat `1` sampai `10` *(di data mentah: 2 kosong dan 6 nilai mustahil `<= 0` yaitu `0, -1, -2, -3`)* | **tidak** | **Pertahankan** (nilai `<= 0` diubah jadi `NaN`) | Sistem POS / Kaggle Supermarket Sales |
| 9 | `Tax 5%` | float64 | Rasio | USD ($) | Besar pajak transaksi sebesar 5% dari `cogs`. | `0.5085` sampai `49.65` | **tidak** | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 10 | `Sales` | float64 | Rasio | USD ($) | Total nilai penjualan termasuk pajak (`cogs + Tax 5%`). | `10.6785` sampai `1042.65` | **tidak** | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 11 | `Date` | datetime64[ns] | Interval | tanggal kalender | Tanggal transaksi penjualan terjadi. | `2019-01-01` sampai `2019-03-30` (89 hari) *(di data mentah: 988 baris `M/D/YYYY` dan 20 baris `DD-MM-YYYY`)* | **tidak langsung** (*quasi-identifier*) | **Pertahankan** (konversi dua format secara terpisah) | Sistem POS / Kaggle Supermarket Sales |
| 12 | `Time` | time / string terstandar | Interval | jam:menit:detik | Jam terjadinya transaksi (jam buka 10:00 sampai 20:59). | `10:00:00` sampai `20:59:00` (1 sel kosong di data mentah) | **tidak langsung** (*quasi-identifier*) | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 13 | `Payment` | category | Nominal | metode bayar | Cara pembayaran yang dipakai pelanggan di kasir. | 3 kategori baku: `Cash`, `Credit card`, `Ewallet` *(di data mentah terpecah menjadi 10 variasi spasi/huruf dan 2 kosong)* | **tidak** | **Pertahankan** (rapikan spasi dan huruf) | Sistem POS / Kaggle Supermarket Sales |
| 14 | `cogs` | float64 | Rasio | USD ($) | *Cost of Goods Sold*, yaitu nilai pokok barang sebelum pajak (`Unit price x Quantity`). | `10.17` sampai `993.00` | **tidak** | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 15 | `gross margin percentage` | float64 | Rasio | persen (%) | Persentase margin kotor per transaksi (`gross income / Sales x 100`). | Tetap `4.761904762` (sekitar 4,76%) pada seluruh baris | **tidak** | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 16 | `gross income` | float64 | Rasio | USD ($) | Pendapatan kotor yang didapat dari transaksi (nilainya sama dengan `Tax 5%`). | `0.5085` sampai `49.65` | **tidak** | **Pertahankan** | Sistem POS / Kaggle Supermarket Sales |
| 17 | `Rating` | float64 | Interval / Ordinal | skor 0 sampai 10 | Nilai kepuasan pelanggan setelah berbelanja. | Skala valid `4.0` sampai `10.0` (rentang 0 sampai 10) *(di data mentah: 2 kosong dan 5 nilai sandi `-999`)* | **tidak** | **Pertahankan** (`-999` diubah jadi `NaN`) | Sistem POS / Kaggle Supermarket Sales |

---

## 2. Kolom Turunan dan Penanda Kualitas (Hasil M2)

Empat kolom tambahan berikut dibuat oleh `notebooks/02_cleaning.ipynb` saat menyimpan `data/processed/supermarket_clean_m2.csv`:

| No | Nama Kolom | Tipe | Satuan | Deskripsi | Sumber |
|---:|---|---|---|---|---|
| 18 | `year_month` | string | `YYYY-MM` | Label bulan transaksi (`2019-01`, `2019-02`, `2019-03`) untuk memudahkan ringkasan per bulan. | Turunan dari `Date` (`02_cleaning.ipynb`) |
| 19 | `quantity_bermasalah` | bool | biner (`True`/`False`) | Penanda 8 baris yang kolom `Quantity`-nya awalnya kosong (2) atau bernilai mustahil `<= 0` (6), supaya nanti bisa dicek ulang pengaruhnya saat analisis. | Turunan validasi (`02_cleaning.ipynb`) |
| 20 | `cogs_seharusnya` | float64 | USD ($) | Hasil hitung ulang `Unit price x Quantity` (terisi 992 baris, kosong pada 8 baris yang `Quantity`-nya kosong). | Turunan validasi (`02_cleaning.ipynb`) |
| 21 | `selisih_cogs` | float64 | USD ($) | Selisih mutlak `|cogs - cogs_seharusnya|` untuk mengecek konsistensi angka (bernilai 0 pada seluruh 992 baris lengkap). | Turunan validasi (`02_cleaning.ipynb`) |

---

## 3. Penanganan Data Pribadi dan Uji $k$-Anonymity

| Kolom | Kategori | Tindakan | Alasan |
|---|---|---|---|
| `Invoice ID` | Pengenal langsung (nomor transaksi) | **Hash (SHA-256, 12 karakter + salt)** | Menyamarkan nomor faktur asli di berkas olahan agar tidak langsung terbaca, sambil tetap menjaga keunikan 1.000 baris. Nilai salt dibaca dari variabel lingkungan `GARAM_TIM`. |
| `Branch`, `City`, `Customer type`, `Gender` | Quasi-identifier | **Pertahankan** | Semua kolom ini dipakai untuk menjawab pertanyaan analisis. Hasil pengecekan $k$-anonymity gabungan 4 kolom ini adalah **$k = 62$** (memenuhi target kelas $k \ge 5$, dengan **0 grup berisi 1 orang**). |
| `Date`, `Time` | Quasi-identifier waktu | **Pertahankan** | Dataset tidak memuat nama, NIK, nomor telepon, email, maupun alamat rumah, sehingga tanggal dan jam transaksi tidak mengarah ke individu tertentu. |
| Kolom lainnya | Bukan data pribadi | **Pertahankan** | Hanya memuat informasi produk dan nilai transaksi. |

---

## 4. Catatan Tambahan

1. **Nilai sandi (*placeholder* angka):** Nilai `-999` pada kolom `Rating` (5 baris) bukan skor kepuasan asli, melainkan penanda nilai rusak di luar skala 0 sampai 10 sehingga diubah menjadi `NaN`.
2. **Dua format tanggal:** Kolom `Date` pada berkas mentah mencampur format `M/D/YYYY` (988 baris) dan `DD-MM-YYYY` (20 baris). Keduanya harus dipisahkan dulu saat konversi agar tanggal dan bulan tidak tertukar.
3. **Nama cabang asli di data:** Nilai `Branch` di dataset Kaggle Fares Ashraf adalah `Alex`, `Cairo`, dan `Giza` (bukan `A`, `B`, `C`), berpasangan tetap dengan `Yangon`, `Mandalay`, dan `Naypyitaw`.
4. **Asumsi mata uang:** Header dataset tidak menyebutkan nama mata uang, tetapi tanda `$` pada kolom `Unit price` menunjukkan satuan dolar (diasumsikan USD).
