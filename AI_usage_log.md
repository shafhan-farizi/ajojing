# AI Usage Log (Kelompok Ajojing)

Dokumen ini mencatat penggunaan AI generatif selama pengerjaan proyek *Exploratory Data Analysis* (KMTI21133) sesuai aturan mata kuliah.

**Aturan yang kami ikuti:**
1. AI hanya dipakai sebagai alat bantu menulis atau mengecek kode, mencari referensi fungsi, dan merapikan susunan dokumen, bukan untuk menentukan kesimpulan tanpa dicek.
2. Semua angka, grafik, dan penjelasan yang dipakai di laporan dicek ulang langsung dari hasil eksekusi kode tim.
3. AI tidak digunakan saat kuis, ujian tertulis UTS, maupun *oral defense*.

---

## Catatan Penggunaan AI

| # | Tanggal | Anggota | Alat | Tujuan | Prompt utama (ringkas) | Bagian yang dihasilkan / diubah | Bagaimana diverifikasi |
|---:|---|---|---|---|---|---|---|
| 1 | 01/10/2026 | Shafhan Farizi | ChatGPT | Mencari contoh fungsi Python untuk hashing SHA-256 12 karakter dengan salt dan perhitungan $k$-anonymity | `"Buatkan fungsi Python untuk SHA-256 hash 12 karakter dengan salt dari env var dan fungsi cek k-anonymity dengan groupby"` | Fungsi `samarkan()` dan `cek_k()` pada `notebooks/P03_Tugas_kelompok_ajojing.ipynb` | Kode dijalankan langsung pada dataset tim: dicek dua input sama menghasilkan hash identik, dua input berbeda menghasilkan hash berbeda, 1.000 ID tetap unik, dan hasil `cek_k` memberi `k = 62` dengan `group_1_orang = 0` (dibandingkan manual dengan `value_counts()`). |
| 2 | 11/10/2026 | Shafhan Farizi | ChatGPT | Menyusun kerangka kode pemeriksaan 9 langkah kualitas data pada dataset Supermarket Sales | `"Bantu susun kode pandas untuk memeriksa missing value, placeholder, spasi tepi, duplikat, aturan rentang, dan konsistensi cogs/Tax 5%/Sales"` | Sel pemeriksaan pada `notebooks/P04_Tugas_kelompok_ajojing.ipynb` | Seluruh sel dijalankan di Jupyter/Colab; hasil dimensi 1.000 baris, jumlah kosong, dan hasil pengecekan aturan rentang dicocokkan langsung dengan `df.info()` dan `df.describe()`. |
| 3 | 19/10/2026 | Shafhan Farizi | ChatGPT | Merapikan tabel Markdown untuk `cleaning_log.md` dan `README.md` | `"Rapikan format tabel Markdown cleaning log dan README agar sesuai template M2 tanpa mengubah angka temuan"` | `README.md` dan `cleaning_log.md` (versi awal M2) | Dibaca ulang baris per baris terhadap `TEMPLATE_cleaning_log.md`; beberapa bagian yang masih kurang sesuai lalu kami revisi kembali pada Desember 2026. |
| 4 | 25/11/2026 | Shafhan Farizi | ChatGPT | Membantu membuat skrip pengotoran dataset Supermarket Sales secara terkontrol agar ada anomali nyata untuk dibersihkan | `"Buatkan simulasi pengotoran dataset Supermarket Sales: 8 duplikat, 24 variasi teks, 10 missing, 6 quantity <=0, 5 rating -999, 8 harga berawalan $, dan 20 tanggal DD-MM-YYYY lengkap dengan log injeksi"` | `data/raw/SuperMarket_Analysis_simulated_dirty.csv` beserta log injeksi 81 baris | Dicek ulang memakai skrip Python pada berkas CSV hasil: jumlah baris tepat 1.008, duplikat persis 8, sel kosong awal 10, `Unit price` bertanda `$` sebanyak 8, `Quantity <= 0` sebanyak 6, `Rating == -999` sebanyak 5, tanggal format `-` sebanyak 20, `Product line` 16 unik, dan `Payment` 10 unik. |
| 5 | 14/12/2026 | Shafhan Farizi | Gemini (Antigravity) | Memeriksa kelengkapan tugas P02 sampai P05 terhadap syarat di Elena, membantu merapikan `01_quality.ipynb` dan `02_cleaning.ipynb` pada dataset kotor simulasi, serta merapikan tata letak laporan M1 dan M2 | `"Periksa kelengkapan tugas di Elena terhadap folder lokal, lalu bantu perbaiki tugas pertemuan 2 sampai 5 memakai dataset simulated dirty sesuai instruksi dan rapikan format laporan"` | `README.md`, `data_dictionary.md`, `cleaning_log.md`, `notebooks/01_quality.ipynb`, `notebooks/02_cleaning.ipynb`, `reports/data_quality_report.docx/.pdf`, `reports/M1_Ajojing_0110223019.pdf`, `P02_Kuis1`, `P03_Praktikum` | Seluruh 7 notebook dijalankan ulang dari awal sampai akhir (*Restart & Run All*) tanpa error, 14 pernyataan `assert` pada `02_cleaning.ipynb` lulus semua, setiap angka di laporan dicocokkan langsung dengan output notebook dan CSV hasil, serta `python cek_m2.py` keluar dengan status LULUS. |

---

## Catatan Verifikasi

Setiap penggunaan AI di atas dicek kembali lewat eksekusi kode dan pemeriksaan berkas secara langsung. Beberapa kekeliruan yang sempat ada pada draf sebelumnya (seperti penulisan nama cabang `Cabang A` yang seharusnya `Alex, Cairo, Giza` serta rentang tanggal `9 Maret 2019` yang seharusnya `30 Maret 2019`) berhasil ditemukan dan diperbaiki saat verifikasi ulang kode.
