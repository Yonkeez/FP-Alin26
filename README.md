# Analisis Eksplorasi Data (EDA) Game Catur LiChess

**Final Project Aljabar Linear** — Analisis faktor yang berhubungan dengan kemenangan bidak Putih (`WhiteWin`) pada dataset **Chess Games (LiChess)** menggunakan **PySpark** dan verifikasi **Aljabar Linear**.

- **Penyusun:** Mahardika Indra Pratama Ilyasa (`5054251045`)
- **Dataset:** [Chess Games (Kaggle, arevel)](https://www.kaggle.com/datasets/arevel/chess-games) (~6,2 juta game catur dari `lichess.org`, 15 kolom)
- **Sampel Analisis:** 10% sampel acak (`625.168` baris awal → `624.704` game bersih siap analisis)

---

## Struktur Repositori

```text
FP-Alin26/
├── FP-ALIN-5054251045.ipynb   # Notebook utama (PySpark EDA, analisis faktor kemenangan Putih, verifikasi matriks korelasi)
├── output/                    # Kumpulan hasil eksekusi notebook
│   ├── hasil_output.md        # Rangkuman seluruh output teks, tabel, dan grafik dari notebook
│   └── *.png                  # Grafik visualisasi hasil analisis (01 s.d. 09)
├── .gitignore
└── README.md
```

---

## Alur Analisis

1. **Setup & Memuat Data (PySpark):** Membaca file CSV besar secara terdistribusi, mengonversi tipe kolom (`UTCDate`, `WhiteElo`, `BlackElo`, `WhiteRatingDiff`, `BlackRatingDiff`), dan mengambil sampel acak 10%.
2. **Kebersihan Data:** Membuang **1** baris duplikat (berdasarkan `White`, `Black`, `UTCDate`, `UTCTime`) dan **463** baris dengan *missing value* (`WhiteRatingDiff`/`BlackRatingDiff`), menyisakan **624.704** game bersih.
3. **Persiapan Fitur (*Feature Engineering*):**
   - `n_moves`: jumlah langkah (ply) dari notasi aljabar `AN`.
   - `Result` & `WhiteWin`: mengubah hasil game menjadi `1` (Putih menang), `0` (seri), `-1` (Hitam menang), serta target biner `WhiteWin` (`1` = Putih menang, `0` = seri/Hitam menang).
   - `TimeControlName`: menyederhanakan `Event` menjadi `Blitz`, `Bullet`, `Rapid/Classical`, `Correspondence`, dan `Other`.
   - `EloDiff`: menghitung `WhiteElo - BlackElo`.
4. **Analisis Distribusi & Pola Waktu:** Sebaran fitur numerik (histogram), fitur kategorikal (jenis permainan, 10 ECO terpopuler, cara game berakhir, hasil game), serta pola aktivitas harian dan per jam UTC.
5. **Faktor Kemenangan Putih & Verifikasi Aljabar Linear:**
   - Komposisi target `WhiteWin`.
   - Matriks korelasi, peringkat korelasi dengan `WhiteWin`, serta verifikasi manual dengan perkalian matriks:
     $$R = \frac{Z^\top Z}{n - 1}$$
     yang terbukti identik dengan `.corr()` (`True`).
   - Sebaran fitur per kelas (KDE) dan tabel rata-rata fitur per kelas.
   - Persentase kemenangan Putih per kategori (`TimeControlName`, `Termination`, `ECO`) dan berdasarkan kelompok `EloDiff`.

---

## Ringkasan Temuan Utama

- **Keunggulan Putih:** Putih menang **49,7%** (**310.670** game) vs Tidak menang **50,3%** (**314.034** game). Dibandingkan Hitam menang saja (**46,5%** / **290.272** game; seri **3,8%**), Putih menang sedikit lebih sering, yang mengindikasikan keunggulan kecil dari langkah pertama.
- **Korelasi dengan `WhiteWin`:** Fitur sebelum game yang paling berkorelasi adalah `EloDiff` (**+0,366**), diikuti `BlackElo` (**-0,146**) dan `WhiteElo` (**+0,133**). `WhiteRatingDiff` (**+0,512**) dan `BlackRatingDiff` (**-0,535**) berkorelasi kuat karena merupakan akibat yang dihitung setelah game selesai.
- **Pembeda Antar Kelas:** `EloDiff` (rata-rata **+76,16** saat Putih menang vs **-72,05** saat tidak menang; selisih **+148,21**) memisahkan kedua kelas dengan jelas, sedangkan `n_moves` hampir menumpuk penuh (**95,87** vs **102,71**).
- **Pengaruh Selisih Rating (`EloDiff`):** Peluang menang Putih naik tajam dari **9,6%** (`EloDiff = -500`) menjadi **93,3%** (`EloDiff = +500`), melewati 50% pada kelompok `EloDiff = 0` (**54,7%**).
- **Kandidat Penyebab vs Akibat:** `EloDiff`, `WhiteElo`, `BlackElo`, `TimeControlName`, dan `ECO` diketahui sebelum game dimulai (*kandidat penyebab*), sedangkan `WhiteRatingDiff`, `BlackRatingDiff`, `n_moves`, dan `Termination` baru diketahui setelah game berakhir (*akibat*).

---

## Cara Menjalankan

Notebook dirancang untuk dijalankan di **Google Colab** (atau lingkungan PySpark lokal dengan dataset Kaggle `arevel/chess-games`):

1. Buka `FP-ALIN-5054251045.ipynb` di Google Colab.
2. Jalankan seluruh sel secara berurutan (dataset akan diunduh otomatis melalui `kagglehub`, atau atur `CSV_PATH` ke lokasi file CSV lokal).
