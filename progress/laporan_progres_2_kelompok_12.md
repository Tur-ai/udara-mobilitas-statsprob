# LAPORAN PROGRES 2
**Proyek Case-Based Learning Statistika dan Probabilitas**  
**Kualitas Udara dan Mobilitas Perkotaan**

| Informasi Proyek | Detail |
| :--- | :--- |
| **Judul Proyek** | Kualitas Udara dan Mobilitas Perkotaan |
| **Nomor Kelompok** | Kelompok 12 \| Tema: B (Kualitas Udara & Mobilitas Perkotaan) |
| **Nama File Data** | `Kelompok_12_Tema_B_Kualitas_Udara.csv` (350 observasi, 9 kolom) |
| **Cakupan Laporan** | Progres 2 (Pemodelan Probabilitas dan Distribusi) |
| **Perangkat Lunak** | Python (`pandas`, `SciPy`, `matplotlib`, `seaborn`) pada Google Colab; kode di folder `notebooks/` |

---

## Pernyataan Kontribusi Anggota

| No | Nama Lengkap – NIM | Peran | Kontribusi | TTD |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Azhar Faturrahman - 257006111023 | Project Lead | 20% | |
| 2 | Fakhir Muhammad Sami - 257006111057 | Data Engineer | 10% | |
| 3 | Rafli Adriana Saputra - 257006111004 | Probability & Inference Analyst | 10% | |
| 4 | Muhammad Alfarizi Hudmawan - 257006111085 | Regression & Modeling Analyst | 40% | |
| 5 | Salman Alfarisy Isnurdian - 257006111031 | Data Visualizer & Editor | 10% | |
| 6 | Rizky Haviz - 257006111024 | Technical Writer & Presentation Lead | 10% | |

*Total kontribusi harus 100% dan mencerminkan kerja sebenarnya. Nama, NIM, persentase, dan tanda tangan diisi oleh anggota kelompok.*

---

## Ringkasan Eksekutif Progres 2

Laporan ini merangkum tahap kedua analisis data kualitas udara dan mobilitas perkotaan Kelompok 12 (**Pemodelan Probabilitas dan Distribusi**). Seluruh angka dihitung dari dataset bersih resmi (`data/Kelompok_12_data_bersih.csv`, $N=345$) dan dapat ditelusuri ke notebook serta berkas di folder `outputs/`.

* **Peluang (Progres 2):** $P(\text{Tidak Sehat}) = 0,0783$. Model Normal untuk $\text{PM}_{2,5}$ cukup memadai ($P(X > 65) = 7,43\%$ vs $7,83\%$ aktual). Pada Binomial $n = 20$, $P(X = 4) = 4,93\%$ dan $P(X \ge 5) = 1,68\%$.
* **Catatan Penting:** Variasi $\text{PM}_{2,5}$ lebih banyak dijelaskan oleh zona lokasi ($\eta^2 = 0,416$) daripada oleh jam sibuk. Seluruh temuan bersifat asosiasi dari data observasional, bukan bukti sebab-akibat.

---

## Progres 2: Pemodelan Probabilitas dan Distribusi

* **Kelompok / Tema:** Kelompok 12 - Tema B: Kualitas Udara & Mobilitas Perkotaan
* **Penanggung Jawab:** Probability & Inference Analyst dan Project Lead
* **Notebook:** `02a_Probability_Peluang_Distribusi.ipynb`
* **Data:** `data/Kelompok_12_data_bersih.csv` ($N = 345$)

### 1. Penyelarasan Data

Seluruh anggota memakai satu sumber data, yaitu dataset bersih resmi dengan $N = 345$ observasi. Jalur pembacaan berkas pada notebook pemodelan disesuaikan dengan struktur repositori, dan draf metodologi pembersihan serta log rapat diperbarui sebelum analisis dijalankan.

### 2. Peluang Empiris dan Peluang Bersyarat

Peluang empiris dihitung sebagai frekuensi relatif: $P(A) = \text{jumlah kasus } A / 345$. Peluang bersyarat dihitung dengan $P(A \mid B) = n(A \cap B) / n(B)$.

**Tabel 7. Peluang empiris dan bersyarat**

| Kejadian | Jumlah kasus | Peluang | Persentase |
| :--- | :--- | :--- | :--- |
| $P(\text{Status\_Udara} = \text{Tidak Sehat})$ | $27/345$ | $0,0783$ | $7,83\%$ |
| $P(\text{Jam\_Sibuk} = \text{Ya})$ | $138/345$ | $0,4000$ | $40,00\%$ |
| $P(\text{Indeks\_PM25} > 55)$ | $77/345$ | $0,2232$ | $22,32\%$ |
| $P(\text{Tidak Sehat} \mid \text{Jam Sibuk} = \text{Ya})$ | $12/138$ | $0,0870$ | $8,70\%$ |
| $P(\text{Tidak Sehat} \mid \text{Jam Sibuk} = \text{Tidak})$ | $15/207$ | $0,0725$ | $7,25\%$ |

* **Interpretasi:** Secara keseluruhan sekitar $7,83\%$ pengamatan berstatus Tidak Sehat. Pada jam sibuk peluangnya $8,70\%$, sedangkan di luar jam sibuk $7,25\%$. Rasio $P(\text{Tidak Sehat} \mid \text{Jam Sibuk}) / P(\text{Tidak Sehat}) = 0,0870 / 0,0783 = 1,11$, yaitu hanya sekitar $11\%$ lebih tinggi dari peluang umum. Jika kedua kejadian benar-benar bebas, rasio ini akan bernilai $1$. Selisih yang kecil ini diuji signifikansinya pada Progres 3 (Chi-Square).
* **Peluang bersyarat tambahan menurut zona:** Peluang Tidak Sehat sangat berbeda antar zona:
  * $P(\text{Tidak Sehat} \mid \text{Pusat Kota}) = 26/136 = 19,12\%$
  * $P(\text{Tidak Sehat} \mid \text{Kawasan Kampus}) = 1/130 = 0,77\%$
  * $P(\text{Tidak Sehat} \mid \text{Pinggiran}) = 0/79 = 0,00\%$  
  Dari 27 kejadian Tidak Sehat, 26 ($96,3\%$) terjadi di Pusat Kota. Lokasi tampak jauh lebih menentukan daripada jam sibuk.

### 3. Pemodelan Distribusi Normal pada `Indeks_PM25`

Variabel kontinu utama adalah `Indeks_PM25` dengan parameter sampel $\mu = 41,85$ dan $s = 16,03$. Koefisien *skewness* $-0,068$ menunjukkan sebaran yang praktis simetris.

*(Catatan Visual - Gambar 6: Histogram mengikuti kurva Normal dengan baik di bagian tengah, dan titik pada Normal Q-Q plot mendekati garis diagonal).*

Aturan empiris $68\text{--}95\text{--}99,7$ juga dipenuhi dengan selisih kecil:

**Tabel 8. Aturan empiris: teori Normal vs data aktual**

| Rentang | Teori Normal ($\%$) | Data aktual ($\%$) | Selisih (poin $\%$) |
| :--- | :--- | :--- | :--- |
| $\mu \pm 1s$ | $68,27$ | $67,25$ | $-1,02$ |
| $\mu \pm 2s$ | $95,45$ | $95,65$ | $0,20$ |
| $\mu \pm 3s$ | $99,73$ | $100,00$ | $0,27$ |

* **Uji formal:** Uji Shapiro-Wilk menghasilkan $W = 0,9913$ dengan $\text{p-value} = 0,0402$. Pada $\alpha = 0,05$, $H_0$ (data normal) ditolak, tetapi hanya tipis di bawah batas. Penyimpangannya kecil dan wajar untuk sampel sebesar $N = 345$; bentuk sebaran sedikit lebih datar daripada Normal (kurtosis berlebih $-0,54$). Uji Kolmogorov-Smirnov terhadap $N(41,85;\; 16,03)$ memberi $p = 0,656$, namun nilai ini cenderung terlalu longgar karena parameter diestimasi dari sampel yang sama. Kesimpulannya, $\text{PM}_{2,5}$ tidak persis Normal, tetapi Normal layak dipakai sebagai pendekatan untuk menghitung peluang.

Dua skenario peluang dihitung dengan skor $Z = (x - \mu)/s$:

**Tabel 9. Peluang menurut model Normal dibandingkan proporsi aktual**

| Skenario | Skor $Z$ | Peluang Normal | Proporsi aktual | Selisih |
| :--- | :--- | :--- | :--- | :--- |
| $P(X > 65)$ - Tidak Sehat | $1,445$ | $0,0743$ ($7,43\%$) | $0,0783$ ($7,83\%$) | $-0,0040$ |
| $P(X \le 35)$ - Baik | $-0,427$ | $0,3347$ ($33,47\%$) | $0,3652$ ($36,52\%$) | $-0,0306$ |

* **Interpretasi (Gambar 7):** Model Normal memperkirakan $7,43\%$ pengamatan masuk kategori Tidak Sehat (aktual $7,83\%$) dan $33,47\%$ masuk kategori Baik (aktual $36,52\%$). Untuk Tidak Sehat selisihnya hanya $0,40$ poin persentase; untuk Baik selisihnya $3,06$ poin, kemungkinan karena sebaran data sedikit lebih datar daripada kurva Normal teoretis. Secara praktis, model Normal cukup baik untuk perkiraan kasar, tetapi sedikit meremehkan peluang udara Baik.

### 4. Pemodelan Distribusi Binomial ($n = 20$)

Variabel biner yang dipilih adalah "`Status_Udara` = Tidak Sehat" (sukses) versus lainnya (gagal), dengan proporsi sukses $p = 27/345 = 0,0783$. Jika 20 titik pengukuran dipilih acak, jumlah titik Tidak Sehat $X \sim \text{Binomial}(20;\; 0,0783)$ dengan rumus:

$$P(X = k) = C(20, k) p^k (1 - p)^{20 - k}$$

Nilai harapan $E(X) = np = 1,57$ titik dan simpangan baku $\sqrt{np(1-p)} = 1,20$ titik.

**Tabel 10. Distribusi Binomial ($n = 20$; $p = 0,0783$)**

| $k$ | $P(X = k)$ | $P(X \le k)$ | $P(X \ge k)$ |
| :--- | :--- | :--- | :--- |
| 0 | $0,1960$ | $0,1960$ | $1,0000$ |
| 1 | $0,3328$ | $0,5287$ | $0,8040$ |
| 2 | $0,2684$ | $0,7971$ | $0,4713$ |
| 3 | $0,1367$ | $0,9339$ | $0,2029$ |
| 4 | $0,0493$ | $0,9832$ | $0,0661$ |
| 5 | $0,0134$ | $0,9966$ | $0,0168$ |
| 6 | $0,0028$ | $0,9994$ | $0,0034$ |
| 7 | $0,0005$ | $0,9999$ | $0,0006$ |
| 8 | $0,0001$ | $1,0000$ | $0,0001$ |
| 9–20 | $\approx 0,0000$ | $1,0000$ | $\approx 0,0000$ |

* **Interpretasi (Gambar 8):** Peluang menemukan tepat 4 titik Tidak Sehat dari 20 adalah $P(X = 4) = 0,0493$ ($4,93\%$). Peluang menemukan paling sedikit 5 titik Tidak Sehat adalah $P(X \ge 5) = 0,0168$ ($1,68\%$), sehingga kejadian tersebut tergolong langka. Sebaliknya, peluang menemukan minimal 1 titik Tidak Sehat adalah $P(X \ge 1) = 0,8040$ ($80,40\%$); inspeksi 20 titik hampir pasti menemukan setidaknya satu titik bermasalah.
* **Batasan:** Model Binomial mengasumsikan setiap titik saling bebas dengan peluang sama. Padahal peluang Tidak Sehat sangat berbeda antar zona ($19,12\%$ di Pusat Kota vs hampir $0\%$ di zona lain), sehingga hasil di atas hanyalah pendekatan. Jika titik pengukuran lebih banyak dipilih dari Pusat Kota, peluang aktualnya akan lebih tinggi.

### 5. Kesimpulan Progres 2

1. Peluang umum udara Tidak Sehat adalah $7,83\%$; selisih antara jam sibuk ($8,70\%$) dan di luar jam sibuk ($7,25\%$) kecil.
2. Model Normal ($\mu = 41,85$; $s = 16,03$) cukup layak untuk $\text{PM}_{2,5}$ walau uji Shapiro-Wilk menolak kenormalan secara tipis ($p = 0,040$).
3. Pada Binomial $n = 20$, $P(X = 4) = 4,93\%$ dan $P(X \ge 5) = 1,68\%$, dengan harapan $1,57$ titik Tidak Sehat per 20 pengukuran.

### Daftar Keluaran Progres 2
* **Notebook:** `notebooks/02a_Probability_Peluang_Distribusi.ipynb`
* **Tabel:** `outputs/tables/02a_peluang_empiris_bersyarat.csv`, `02_normal_aturan_empiris.csv`, `02_normal_peluang.csv`, `02_binomial_tabel.csv`
* **Grafik:** `outputs/figures/02_normal_histogram_qq.png`, `02_normal_area_peluang.png`, `02_binomial_pmf.png`
* **Draf laporan dan log:** `reports/draft/03_interpretasi_hasil_per_uji.md` dan `05_log_rapat_dan_review.md`