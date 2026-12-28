# Ringkasan Output Notebook (`FP-ALIN-5054251045.ipynb`)

File ini berisi seluruh output teks, tabel, dan visualisasi yang dihasilkan dari eksekusi notebook pada sampel acak 10% dataset LiChess.

## Sel 9
`if CSV_PATH is None:`

```text
Membaca: /root/.cache/kagglehub/datasets/arevel/chess-games/versions/1/chess_games.csv
```

```text
                Event            White       Black Result     UTCDate  \
0          Classical           eisaaaa    HAMID449    1-0  2016.06.30   
1              Blitz            go4jas  Sergei1973    0-1  2016.06.30   
2   Blitz tournament   Evangelistaizac      kafune    1-0  2016.06.30   
3     Correspondence            Jvayne    Wsjvayne    1-0  2016.06.30   
4   Blitz tournament            kyoday   BrettDale    0-1  2016.06.30   

    UTCTime WhiteElo BlackElo WhiteRatingDiff BlackRatingDiff  ECO  \
0  22:00:01     1901     1896            11.0           -11.0  D10   
1  22:00:01     1641     1627           -11.0            12.0  C20   
2  22:00:02     1647     1688            13.0           -13.0  B01   
3  22:00:02     1706     1317            27.0           -25.0  A00   
4  22:00:02     1945     1900           -14.0            13.0  B90   

                                         Opening TimeControl   Termination  \
0                                   Slav Defense       300+5  Time forfeit   
1                      King's Pawn Opening: 2.b3       300+0        Normal   
2  Scandinavian Defense: Mieses-Kotroc Variation       180+0  Time forfeit   
3                           Van't Kruijs Opening           -        Normal   
4    Sicilian Defense: Najdorf, Lipnitsky Attack       180+0  Time forfeit   

                                                            AN  
0  1. d4 d5 2. c4 c6 3. e3 a6 4. Nf3 e5 5. cxd5 e4 6. Ne5 c...  
1  1. e4 e5 2. b3 Nf6 3. Bb2 Nc6 4. Nf3 d6 5. d3 g6 6. Nbd2...  
2  1. e4 d5 2. exd5 Qxd5 3. Nf3 Bg4 4. Be2 Nf6 5. Nc3 Qd8 6...  
3  1. e3 Nf6 2. Bc4 d6 3. e4 e6 4. Nf3 Nxe4 5. Nd4 Nxf2 6. ...  
4  1. e4 c5 2. Nf3 d6 3. d4 cxd4 4. Nxd4 Nf6 5. Nc3 a6 6. B...
```

## Sel 10
`df = raw.select(`

```text
root
 |-- Event: string (nullable = true)
 |-- White: string (nullable = true)
 |-- Black: string (nullable = true)
 |-- Result: string (nullable = true)
 |-- ECO: string (nullable = true)
 |-- Opening: string (nullable = true)
 |-- TimeControl: string (nullable = true)
 |-- Termination: string (nullable = true)
 |-- AN: string (nullable = true)
 |-- UTCTime: string (nullable = true)
 |-- UTCDate: date (nullable = true)
 |-- WhiteElo: integer (nullable = true)
 |-- BlackElo: integer (nullable = true)
 |-- WhiteRatingDiff: double (nullable = true)
 |-- BlackRatingDiff: double (nullable = true)
```

## Sel 12
`df = df.cache()                    # simpan di memori supaya tidak membaca ulang file CSV`

```text
Jumlah baris awal   : 625,168
Jumlah duplikat     : 1
Jumlah baris unik   : 625,167
```

## Sel 14
`def laporan_missing(data):`

```text
                 jumlah_missing
Event                         0
White                         0
Black                         0
Result                        0
ECO                           0
Opening                       0
TimeControl                   0
Termination                   0
AN                            0
UTCTime                       0
UTCDate                       0
WhiteElo                      0
BlackElo                      0
WhiteRatingDiff             463
BlackRatingDiff             463
```

## Sel 15
`# Cek Termination pada baris yang RatingDiff-nya kosong sebelum dropna()`

```text
    Termination  count
0  Time forfeit    113
1     Abandoned    132
2        Normal    218
```

## Sel 16
`df_bersih = df.dropna().cache()    # buang baris yang punya sel kosong di kolom mana pun`

```text
Baris dibuang karena missing: 463
Baris tersisa               : 624,704
Total missing sekarang      : 0
```

## Sel 18
`token_langkah = F.filter(`

```text
  summary            n_moves
0   count             624704
1    mean  99.17014618123143
2  stddev  96.34083244916131
3     min                  1
4     max               1180
```

## Sel 20
`df = (df.filter(F.col("Result").isin("1-0", "0-1", "1/2-1/2"))    # buang game belum selesai ("*")`

```text
   Result   count
0      -1  290272
1       0   23762
2       1  310670
```

## Sel 22
`df.groupBy("Event").count().orderBy(F.desc("count")).limit(10).toPandas()`

```text
                    Event   count
0                  Blitz   233497
1              Classical   150121
2                 Bullet   119839
3      Bullet tournament    54892
4       Blitz tournament    47460
5   Classical tournament    16650
6         Correspondence     2244
7              Classical        1
```

## Sel 23
`event = F.lower(F.trim(F.col("Event")))`

```text
   TimeControlName   count
0            Blitz  280957
1           Bullet  174731
2  Rapid/Classical  166772
3   Correspondence    2244
```

## Sel 25
`df = df.withColumn("EloDiff", F.col("WhiteElo") - F.col("BlackElo")).cache()`

```text
Jumlah game siap analisis: 624,704
```

```text
             White         Black  Result  ECO  \
0  -siimiieicalul-  SebiSunshine      -1  C00   
1             0203        Glupix      -1  C55   
2       1111112222     alanovisk      -1  B07   
3      18844079512       VTumane       1  B20   
4      18844079512         hdj42       1  C02   

                                                 Opening TimeControl  \
0                         French Defense: Horwitz Attack        30+0   
1                 Italian Game: Anti-Fried Liver Defense       180+3   
2                          Pirc Defense: Byrne Variation       240+0   
3                       Sicilian Defense: Bowdler Attack       900+0   
4  French Defense: Advance Variation, Nimzowitsch System      300+10   

    Termination   UTCTime     UTCDate  WhiteElo  BlackElo  WhiteRatingDiff  \
0  Time forfeit  12:34:07  2016-07-11      1773      1775            -10.0   
1        Normal  08:07:05  2016-07-06      1455      1649             -5.0   
2  Time forfeit  21:38:18  2016-07-15      1623      1922             -4.0   
3        Normal  11:26:00  2016-07-03      1739      1733             10.0   
4        Normal  14:47:25  2016-07-22      1735      1783             12.0   

   BlackRatingDiff  n_moves  WhiteWin  TimeControlName  EloDiff  
0             11.0      300         0           Bullet       -2  
1              5.0       78         0            Blitz     -194  
2              4.0       66         0            Blitz     -299  
3            -10.0      117         1  Rapid/Classical        6  
4            -16.0       89         1  Rapid/Classical      -48
```

## Sel 27
`tgl = df.agg(F.min("UTCDate").alias("awal"), F.max("UTCDate").alias("akhir")).first()`

```text
Data berada pada rentang 2016-06-30 sampai 2016-07-31
```

```text
summary             count     mean  stddev     min     max
WhiteElo         624704.0  1741.78  265.30   761.0  2974.0
BlackElo         624704.0  1740.33  266.64   768.0  2977.0
EloDiff          624704.0     1.45  202.46 -1450.0  1416.0
WhiteRatingDiff  624704.0     0.57   22.78  -555.0   673.0
BlackRatingDiff  624704.0    -0.36   21.57  -593.0   661.0
n_moves          624704.0    99.17   96.34     1.0  1180.0
```

## Sel 29
`pecahan = min(1.0, PLOT_SAMPLE / n_final)`

```text
Sampel untuk plot: 100,451 baris
```

## Sel 30
`n_kolom = 3`

![01_distribusi_fitur_numerik.png](./01_distribusi_fitur_numerik.png)

## Sel 32
`def hitung(kolom, top=None):`

![02_distribusi_fitur_kategorikal.png](./02_distribusi_fitur_kategorikal.png)

## Sel 34
`per_hari = df.groupBy("UTCDate").count().orderBy("UTCDate").toPandas()`

![03_pola_waktu_harian_dan_jam.png](./03_pola_waktu_harian_dan_jam.png)

## Sel 37
`label_kelas = {1: "White menang", 0: "Tidak menang (seri / Black menang)"}`

```text
Putih menang: 49.7%  |  Tidak menang: 50.3%
```

![04_komposisi_target_whitewin.png](./04_komposisi_target_whitewin.png)

## Sel 39
`kolom_korelasi = fitur_numerik + ["WhiteWin"]`

![05_matriks_korelasi.png](./05_matriks_korelasi.png)

## Sel 42
`korelasi_target = korelasi["WhiteWin"].drop("WhiteWin").sort_values()      # korelasi tiap fitur den`

```text
BlackRatingDiff   -0.535
BlackElo          -0.146
n_moves           -0.035
WhiteElo           0.133
EloDiff            0.366
WhiteRatingDiff    0.512
Name: WhiteWin, dtype: float64
```

![06_peringkat_korelasi_whitewin.png](./06_peringkat_korelasi_whitewin.png)

## Sel 44
`data_num = sampel[kolom_korelasi]`

```text
Sama dengan .corr()? True
```

## Sel 46
`sampel["Kelas"] = sampel["WhiteWin"].map(label_kelas)         # beri nama kelas agar legenda mudah d`

![07_kde_fitur_per_kelas.png](./07_kde_fitur_per_kelas.png)

## Sel 48
`rata_kelas = sampel.groupby("Kelas")[fitur_numerik].mean().T       # baris = fitur, kolom = kelas`

```text
Kelas            Tidak menang (seri / Black menang)  White menang  selisih
WhiteElo                                    1706.35       1776.72    70.37
BlackElo                                    1778.40       1700.56   -77.84
EloDiff                                      -72.05         76.16   148.21
WhiteRatingDiff                              -11.13         12.32    23.45
BlackRatingDiff                               11.19        -12.18   -23.37
n_moves                                      102.71         95.87    -6.84
```

## Sel 50
`def persen_putih_menang(kolom, top=None):`

![08_persentase_putih_menang_per_kategori.png](./08_persentase_putih_menang_per_kategori.png)

## Sel 52
`selisih = (df.withColumn("kelompok",`

```text
          jumlah_game  white_menang      seri  black_menang
kelompok                                                   
-500            19190      0.095727  0.016154      0.888119
-400            19969      0.170014  0.026040      0.803946
-300            40007      0.237908  0.034319      0.727773
-200            81237      0.332139  0.039280      0.628581
-100           148794      0.441315  0.043799      0.514886
 0             151153      0.547101  0.043473      0.409426
 100            82497      0.656775  0.039432      0.303793
 200            41482      0.757799  0.031122      0.211080
 300            20570      0.829023  0.022120      0.148858
 400            10415      0.878157  0.018051      0.103793
 500             9390      0.933014  0.009904      0.057082
```

![09_hasil_game_vs_elodiff.png](./09_hasil_game_vs_elodiff.png)

