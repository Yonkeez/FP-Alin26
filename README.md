# ♟️ Analisis Eksplorasi Data dan Korelasi Antar Class pada Game Catur LiChess

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-Distributed-E25A1C?logo=apachespark&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-EDA-150458?logo=pandas&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle%20Chess%20Games-20BEFF?logo=kaggle&logoColor=white)
![Mata Kuliah](https://img.shields.io/badge/Final%20Project-Aljabar%20Linear-1E5A30)

> **Faktor apa saja yang berhubungan dengan kemenangan pemain Putih?**
> Eksplorasi ~6,2 juta game catur dari `lichess.org` menggunakan **PySpark**, dilengkapi verifikasi matriks korelasi dengan **aljabar linear**.

- **Penyusun:** Mahardika Indra Pratama Ilyasa (`5054251045`)
- **Dataset:** [Chess Games (Kaggle, arevel)](https://www.kaggle.com/datasets/arevel/chess-games)
- **Sampel analisis:** 10% acak, yaitu `625.168` baris awal menjadi `624.704` game bersih

---

## Daftar Isi

1. [Ringkasan Proyek](#-ringkasan-proyek)
2. [Dataset](#-dataset)
3. [Alur Analisis](#-alur-analisis)
4. [Fitur yang Dianalisis](#-fitur-yang-dianalisis)
5. [Temuan Utama](#-temuan-utama)
6. [Verifikasi Aljabar Linear](#-verifikasi-aljabar-linear)
7. [Galeri Output](#-galeri-output)
8. [Batasan dan Catatan Interpretasi](#-batasan-dan-catatan-interpretasi)
9. [Cara Menjalankan](#-cara-menjalankan)
10. [Struktur Repositori](#-struktur-repositori)
11. [Referensi dan Kredit](#-referensi-dan-kredit)

---

## 🎯 Ringkasan Proyek

**Tujuan:** mencari fitur yang berhubungan dengan kemenangan pemain Putih. Target analisisnya adalah `WhiteWin` (`1` = Putih menang, `0` = seri atau Hitam menang).

**Pertanyaan yang dijawab:**

1. Apakah Putih punya keunggulan, dan seberapa besar?
2. Fitur numerik mana yang paling berkorelasi dengan `WhiteWin`?
3. Fitur mana yang sebarannya paling berbeda antara game yang dimenangkan Putih dan yang tidak?
4. Jenis permainan, cara game berakhir, atau pembukaan apa yang persentase menang Putihnya tinggi atau rendah?
5. Seberapa tajam selisih rating (`EloDiff`) mengubah peluang menang Putih?

**Pendekatan:** EDA tanpa model prediktif. Hubungan antar fitur diperiksa dengan korelasi, perbandingan sebaran dua kelas (KDE), rata-rata per kelas, dan persentase menang per kategori.

---

## 📦 Dataset

~6,2 juta game catur dari `lichess.org`, 15 kolom, satu baris = satu game.

| Kelompok | Kolom | Arti |
|---|---|---|
| Identitas game | `Event`, `White`, `Black` | Jenis permainan, username pemain Putih dan Hitam |
| Hasil | `Result`, `Termination` | `1-0` / `0-1` / `1/2-1/2` / `*`, dan cara game berakhir |
| Waktu | `UTCDate`, `UTCTime`, `TimeControl` | Tanggal dan jam game (UTC), kontrol waktu (mis. `300+0`) |
| Rating | `WhiteElo`, `BlackElo` | Rating Elo kedua pemain sebelum game |
| Perubahan rating | `WhiteRatingDiff`, `BlackRatingDiff` | Naik atau turunnya rating setelah game |
| Pembukaan | `ECO`, `Opening` | Kode pembukaan standar (A00–E99) dan namanya |
| Langkah | `AN` | Seluruh langkah game dalam notasi aljabar |

---

## 🔄 Alur Analisis

```mermaid
flowchart LR
    A["Muat data CSV<br/>(PySpark)"] --> B["Kebersihan data<br/>duplikat dan missing"]
    B --> C["Persiapan fitur<br/>n_moves, WhiteWin, EloDiff"]
    C --> D["Distribusi fitur<br/>dan pola waktu"]
    D --> E["Faktor kemenangan Putih<br/>korelasi, KDE, persen menang"]
    E --> F["Temuan"]
```

1. **Setup dan memuat data:** membaca CSV besar dengan PySpark, mengonversi tipe kolom (`UTCDate`, `WhiteElo`, `BlackElo`, `WhiteRatingDiff`, `BlackRatingDiff`), dan mengambil sampel acak 10%.
2. **Kebersihan data:**

   | Tahap | Jumlah baris |
   |---|---:|
   | Sampel awal | 625.168 |
   | Duplikat dibuang (berdasarkan `White`, `Black`, `UTCDate`, `UTCTime`) | 1 |
   | Missing value dibuang (`WhiteRatingDiff` / `BlackRatingDiff`) | 463 |
   | **Game bersih siap analisis** | **624.704** |

3. **Persiapan fitur (*feature engineering*):**
   - `n_moves`: jumlah langkah (ply) dari notasi `AN`.
   - `Result`: `1` (Putih menang), `0` (seri), `-1` (Hitam menang); game belum selesai (`*`) dibuang.
   - `WhiteWin`: target biner, `1` jika Putih menang, selain itu `0`.
   - `TimeControlName`: penyederhanaan `Event` menjadi `Blitz`, `Bullet`, `Rapid/Classical`, `Correspondence`, `Other`.
   - `EloDiff`: `WhiteElo - BlackElo`.
4. **Distribusi fitur dan pola waktu:** histogram fitur numerik, diagram batang fitur kategorikal, serta aktivitas per hari dan per jam UTC.
5. **Faktor kemenangan Putih:** komposisi target, matriks dan peringkat korelasi, KDE dan rata-rata per kelas, persentase menang per kategori, serta peluang menang menurut kelompok `EloDiff`.

---

## 🧩 Fitur yang Dianalisis

Dari 15 kolom asli, **10 variabel** dianalisis:

| Jenis | Variabel |
|---|---|
| Numerik (6) | `WhiteElo`, `BlackElo`, `EloDiff`\*, `WhiteRatingDiff`, `BlackRatingDiff`, `n_moves`\* |
| Kategorikal (3) | `TimeControlName`\*, `Termination`, `ECO` |
| Target (1) | `WhiteWin`\* |

\* fitur turunan. `UTCDate` dan `UTCTime` dipakai untuk pola waktu.

**Kolom yang tidak dipakai langsung:**

| Kolom | Alasan |
|---|---|
| `White`, `Black` | Username dengan terlalu banyak nilai unik; hanya dipakai sebagai kunci pembuang duplikat |
| `Opening` | Redundan dengan `ECO` |
| `Event`, `AN` | Diolah menjadi `TimeControlName` dan `n_moves` |
| `TimeControl` | Teks mentah (mis. `300+0`), belum diurai |

**Mengapa tanpa *feature selection* formal?** Proyek ini tidak membangun model prediktif, jadi tidak ada model yang perlu diberi masukan terbaik. Kolom dipilih secara manual berdasarkan tujuan analisis, jenis data, dan kualitas kolom. Hubungan tiap fitur dengan `WhiteWin` kemudian diperiksa lewat korelasi, KDE, dan persentase menang.

---

## 🔍 Temuan Utama

### Gambaran data

| Aspek | Hasil |
|---|---|
| Hasil game | Putih menang **49,7%** (310.670), Hitam menang **46,5%** (290.272), seri **3,8%** (23.762) |
| Jenis permainan | Blitz 280.957, Bullet 174.731, Rapid/Classical 166.772, Correspondence 2.244 |
| Pola harian | Stabil di kisaran 19.000–21.500 game per hari sepanjang Juli 2016 |
| Pola jam (UTC) | Tersibuk 16:00–20:00 (>37.000 game/jam), tersepi 03:00–05:00 (±14.000–15.000 game/jam) |
| Rating | `WhiteElo` dan `BlackElo` berdistribusi simetris (rata-rata ±1.741, SD ±266); `EloDiff` terpusat di sekitar 0 |

### Faktor yang berhubungan dengan kemenangan Putih

| Analisis | Temuan |
|---|---|
| **Keunggulan Putih** | Putih menang 49,7% vs tidak menang 50,3%. Dibanding Hitam menang saja (46,5%), Putih sedikit lebih sering menang, mengindikasikan keunggulan kecil dari langkah pertama. |
| **Korelasi dengan `WhiteWin`** | Fitur sebelum game yang paling berkorelasi: `EloDiff` (**+0,366**), lalu `BlackElo` (**−0,146**) dan `WhiteElo` (**+0,133**). `n_moves` nyaris nol (−0,035). |
| **Korelasi kuat yang merupakan akibat** | `WhiteRatingDiff` (**+0,512**) dan `BlackRatingDiff` (**−0,535**) dihitung *setelah* game selesai, sehingga mencerminkan hasil, bukan penyebabnya. |
| **Pembeda antar kelas (KDE dan rata-rata)** | `EloDiff` memisahkan kedua kelas dengan jelas: rata-rata **+76,16** saat Putih menang vs **−72,05** saat tidak (selisih **148,21**). `n_moves` hampir menumpuk penuh (95,87 vs 102,71). |
| **Per kategori** | Per jenis permainan hampir seragam (**47,3%–50,0%**). Per `ECO` lebih lebar: dari **41,8%** (B20) sampai **53,8%** (C41). |
| **Selisih rating** | Peluang menang Putih naik dari **9,6%** (`EloDiff` ≤ −500) menjadi **93,3%** (≥ +500). Kelompok `EloDiff` 0 (mencakup 0 s.d. +99, rata-rata Putih unggul ±50 poin) memberi **54,7%**. |
| **Antar fitur** | `WhiteElo` dan `BlackElo` berkorelasi **+0,71**, konsisten dengan sistem pencocokan lawan yang mempertemukan pemain berating mirip. `EloDiff` tentu berkorelasi dengan keduanya karena dihitung dari keduanya. |

### Kesimpulan

Di antara fitur yang diketahui **sebelum** game, **selisih rating (`EloDiff`)** yang paling berhubungan dengan kemenangan Putih (r = +0,37), disertai indikasi keunggulan kecil Putih secara keseluruhan (49,7% vs 46,5%). Fitur yang diketahui setelah game (`WhiteRatingDiff`, `BlackRatingDiff`, `n_moves`, `Termination`) lebih bersifat **akibat** daripada penyebab.

---

## 📐 Verifikasi Aljabar Linear

Matriks korelasi tidak hanya diambil dari `.corr()`, tetapi juga dihitung langsung dari perkalian matriks. Jika $Z$ adalah data yang sudah distandarisasi (rata-rata 0, simpangan baku 1) dan $n$ jumlah baris:

$$R = \frac{1}{n-1} Z^\top Z$$

Hasilnya **identik** dengan `.corr()` (`np.allclose(...)` bernilai `True`).

```python
data_num = sampel[kolom_korelasi]
Z = (data_num - data_num.mean()) / data_num.std()    # standarisasi tiap kolom
korelasi_manual = (Z.T @ Z) / (len(Z) - 1)           # R = Zᵀ Z / (n - 1)
np.allclose(korelasi_manual.to_numpy(), korelasi.to_numpy())   # True
```

---

## 🖼️ Galeri Output

Seluruh grafik tersimpan di folder [`output/`](output/) (berkas `01` sampai `09`, berurutan sesuai notebook). Rangkuman teks dan tabel ada di [`output/hasil_output.md`](output/hasil_output.md).

| No. | Grafik |
|:--:|---|
| 01 | Histogram fitur numerik (dengan KDE, rata-rata, dan median) |
| 02 | Distribusi fitur kategorikal (jenis permainan, 10 ECO teratas, cara game berakhir, hasil game) |
| 03 | Pola waktu: jumlah game per hari dan per jam UTC |
| 04 | Komposisi target `WhiteWin` |
| 05 | Matriks korelasi fitur numerik dan `WhiteWin` |
| 06 | Peringkat korelasi fitur dengan `WhiteWin` |
| 07 | Sebaran fitur pada dua kelas (KDE) |
| 08 | Persentase Putih menang per kategori |
| 09 | Hasil game berdasarkan selisih rating (`EloDiff`) |

---

## ⚠️ Batasan dan Catatan Interpretasi

- **Korelasi bukan sebab-akibat.** Korelasi Pearson hanya mengukur hubungan *linear*; nilai mendekati 0 berarti tidak ada hubungan linear, bukan tidak ada hubungan sama sekali.
- **Sampel 10%.** Angka bisa sedikit berbeda jika memakai seluruh 6,2 juta game (`SAMPLE_FRACTION = 1.0`).
- **Sebab vs akibat.** `WhiteRatingDiff`, `BlackRatingDiff`, `n_moves`, dan `Termination` baru diketahui setelah game; jika kelak dipakai untuk prediksi, fitur-fitur ini harus dikeluarkan karena akan membocorkan jawaban (*data leakage*).
- **Nilai ekstrem.** `WhiteRatingDiff` dan `BlackRatingDiff` memiliki outlier yang menekan sumbu histogram dan KDE; perbedaannya lebih jelas terlihat pada tabel rata-rata per kelas.
- **Kategori kecil.** `Abandoned` dan `Rules infraction` tampak 100% pada grafik karena jumlah game-nya sangat sedikit; hasilnya tidak stabil.
- **Kelompok `EloDiff`.** Kelompok `0` berisi selisih 0 sampai +99, sehingga 54,7% sebagian berasal dari keunggulan rating, bukan semata keunggulan langkah pertama.
- **Zona waktu.** Semua waktu dalam UTC (WIB = UTC+7). Data mencakup Juli 2016.

---

## 🚀 Cara Menjalankan

Notebook dirancang untuk **Google Colab**, atau lingkungan PySpark lokal.

1. Buka `FP-ALIN-5054251045.ipynb` di Google Colab.
2. Jalankan seluruh sel secara berurutan. Dataset diunduh otomatis lewat `kagglehub` (perlu login Kaggle), atau atur `CSV_PATH` ke file CSV lokal.

**Pengaturan** (sel konfigurasi di awal notebook):

| Variabel | Nilai bawaan | Fungsi |
|---|---|---|
| `CSV_PATH` | `None` | Path file `chess_games.csv`; `None` = unduh otomatis |
| `SAMPLE_FRACTION` | `0.1` | Porsi data yang dipakai (`1.0` = seluruh data, butuh RAM besar) |
| `SEED` | `42` | Angka acak agar hasil dapat diulang |
| `PLOT_SAMPLE` | `100_000` | Jumlah baris sampel yang dipindah ke pandas untuk grafik dan korelasi |

**Pustaka utama:** `pyspark`, `kagglehub`, `pandas`, `numpy`, `matplotlib`, `seaborn`.

> Jika RAM terbatas, turunkan `SAMPLE_FRACTION` (mis. `0.05`) atau kecilkan `spark.driver.memory` pada konfigurasi Spark di notebook.

---

## 🗂️ Struktur Repositori

```text
FP-Alin26/
├── FP-ALIN-5054251045.ipynb   # Notebook utama (PySpark EDA, analisis faktor kemenangan Putih, verifikasi matriks korelasi)
├── output/                    # Hasil eksekusi notebook
│   ├── hasil_output.md        # Rangkuman seluruh output teks, tabel, dan grafik
│   └── *.png                  # Grafik visualisasi hasil analisis (01 s.d. 09)
├── .gitignore
└── README.md
```

---

## 📚 Referensi dan Kredit

- **Dataset:** [Chess Games](https://www.kaggle.com/datasets/arevel/chess-games) oleh *arevel* di Kaggle (data dari `lichess.org`).
- **Notebook acuan:** *Distributed Lichess Data Analysis and Mining* oleh Ruggero Anello (Kaggle). Notebook ini dimodifikasi: bagian klasifikasi dan regresi dibuang, kode dioptimalkan, dan analisis difokuskan pada faktor kemenangan Putih beserta verifikasi aljabar linear.
- **Teknologi:** Python, PySpark, pandas, NumPy, Matplotlib, Seaborn.
