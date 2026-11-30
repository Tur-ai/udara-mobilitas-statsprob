# LAPORAN PROGRES 4
**Korelasi, Regresi Linear Berganda, dan Rekomendasi**  
**Kualitas Udara dan Mobilitas Perkotaan – Kelompok 12 (Tema B)**

| Informasi Proyek | Detail |
| :--- | :--- |
| **Nomor Kelompok** | Kelompok 12 \| Tema: B (Kualitas Udara & Mobilitas Perkotaan) |
| **Penanggung Jawab** | Regression & Modeling Analyst (model dan uji asumsi), Project Lead (rekomendasi), Technical Writer & Presentation Lead (bahasa kebijakan) |
| **Data** | `data/Kelompok_12_data_bersih.csv` ($N = 345$; tanpa nilai kosong) |
| **Notebook** | `03_Regression_Modeling.ipynb` |
| **Model Utama** | `Indeks_PM25 ~ Volume_Kendaraan + Kecepatan_Angin_KmJ` (sesuai panduan tema B) |

---

## Pernyataan Kontribusi Anggota

| No | Nama Lengkap – NIM | Peran | Kontribusi | TTD |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Azhar Faturrahman - 257006111023 | Project Lead | % | *Al* |
| 2 | Fakhir Muhammad Sami - 257006111057 | Data Engineer | % | *Samy* |
| 3 | Rafli Adriana Saputra - 257006111004 | Probability & Inference Analyst | % | *D* |
| 4 | Muhammad Alfarizi Hudmawan - 257006111085 | Regression & Modeling Analyst | % | *A* |
| 5 | Salman Alfarisy Isnurdian - 257006111031 | Data Visualizer & Editor | % | |
| 6 | Rizky Haviz - 257006111024 | Technical Writer & Presentation Lead | % | |

*Total kontribusi harus 100% dan mencerminkan kerja sebenarnya. Nama, NIM, persentase, dan tanda tangan diisi oleh anggota kelompok.*

---

## Ringkasan Progres 4

* **Volume kendaraan adalah penentu utama $\text{PM}_{2,5}$:** Korelasinya $r = 0,807$; setiap tambahan 100 kendaraan menaikkan $\text{PM}_{2,5}$ rata-rata $8,37$ poin (kecepatan angin dianggap tetap).
* **Angin menurunkan $\text{PM}_{2,5}$:** Setiap kenaikan $1\text{ km/jam}$ menurunkan $\text{PM}_{2,5}$ rata-rata $1,13$ poin (volume dianggap tetap).
* **Model sangat baik:** $R^2 = 0,8217$; $\text{Adjusted } R^2 = 0,8207$. Uji-F dan kedua Uji-t signifikan ($p < 0,001$). Kesalahan prediksi tipikal (RMSE) $6,79$ poin.
* **Seluruh asumsi residual terpenuhi:** Shapiro-Wilk $p = 0,953$; Breusch-Pagan $p = 0,402$; $\text{VIF} = 1,014$, sehingga p-value dan selang kepercayaan koefisien layak dipercaya.
* **Zona dan jenis hari "melebur" ke dalam volume:** Setelah volume dan angin dikontrol, zona, jenis hari, dan jam sibuk tidak lagi signifikan. Pusat Kota dan hari kerja memang memiliki volume kendaraan jauh lebih tinggi.
* Empat rekomendasi konkret disusun pada bagian 7.

---

## 1. Matriks Korelasi Pearson

Korelasi Pearson ($r$) mengukur kekuatan dan arah hubungan linear antar variabel numerik: `Volume_Kendaraan`, `Kecepatan_Angin_KmJ`, `Suhu_Celcius`, dan `Indeks_PM25`.

**Tabel 1. Koefisien korelasi dan signifikansinya ($N = 345$)**

| Pasangan variabel | $r$ | p-value | Kekuatan dan arah |
| :--- | :--- | :--- | :--- |
| `Volume` – `Indeks_PM25` | $0,807$ | $2,67 \times 10^{-80}$ | Kuat, positif |
| `Kecepatan_Angin` – `Indeks_PM25` | $-0,316$ | $2,04 \times 10^{-9}$ | Sedang, negatif |
| `Suhu` – `Indeks_PM25` | $-0,100$ | $0,0635$ | Sangat lemah, tidak signifikan |
| `Volume` – `Kecepatan_Angin` | $0,118$ | $0,0282$ | Sangat lemah, positif |
| `Volume` – `Suhu` | $-0,098$ | $0,0705$ | Sangat lemah, tidak signifikan |
| `Kecepatan_Angin` – `Suhu` | $-0,030$ | $0,5763$ | Hampir nol, tidak signifikan |

* **Interpretasi:** Volume kendaraan adalah variabel yang paling kuat berhubungan dengan $\text{PM}_{2,5}$ dan arahnya masuk akal: makin padat lalu lintas, makin banyak emisi. Kecepatan angin berhubungan negatif sedang, sesuai logika fisik bahwa angin menyebarkan polutan. Suhu tidak berkorelasi nyata dengan $\text{PM}_{2,5}$ sehingga tidak dimasukkan ke model utama. Kedua prediktor (volume dan angin) nyaris tidak saling berkorelasi ($r = 0,118$), sehingga tidak ada tanda multikolinearitas; ini dikonfirmasi oleh VIF pada bagian 4. Korelasi tidak membuktikan sebab-akibat.
* **Pola Visual (Gambar 1 & Gambar 2):** Scatter plot volume menunjukkan pola linear yang rapat dengan kemiringan naik; scatter plot angin menunjukkan kemiringan turun dengan sebaran lebih lebar; scatter plot suhu praktis datar.

---

## 2. Model Regresi Linear Berganda

Model dengan metode *Ordinary Least Squares* (OLS), dengan $y = \text{Indeks\_PM25}$, $x_1 = \text{Volume\_Kendaraan}$, dan $x_2 = \text{Kecepatan\_Angin\_KmJ}$:

$$\hat{y} = 18,8112 + 0,08369\,x_1 - 1,12937\,x_2$$

**Tabel 2. Koefisien regresi**

| Variabel | Koefisien ($b$) | Galat baku | $t$ | p-value | CI 95% |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Intersep ($b_0$) | $18,8112$ | $1,1040$ | $17,039$ | $< 0,001$ | $[16,640;\; 20,983]$ |
| `Volume_Kendaraan` ($b_1$) | $0,08369$ | $0,00225$ | $37,218$ | $< 0,001$ | $[0,07927;\; 0,08812]$ |
| `Kecepatan_Angin_KmJ` ($b_2$) | $-1,12937$ | $0,06232$ | $-18,122$ | $< 0,001$ | $[-1,25195;\; -1,00679]$ |

* **Arti koefisien dalam bahasa sehari-hari:**
  * $b_1 = 0,0837$: setiap penambahan 1 kendaraan menaikkan $\text{PM}_{2,5}$ rata-rata $0,0837$ poin; setiap penambahan 100 kendaraan menaikkan $\text{PM}_{2,5}$ sekitar $8,37$ poin, dengan kecepatan angin dianggap tetap.
  * $b_2 = -1,129$: setiap kenaikan angin $1\text{ km/jam}$ menurunkan $\text{PM}_{2,5}$ sekitar $1,13$ poin (kenaikan $5\text{ km/jam}$ menurunkan sekitar $5,65$ poin), dengan volume dianggap tetap.
  * $b_0 = 18,81$: nilai prediksi saat volume $= 0$ dan angin $= 0$. Kondisi ini berada di luar rentang data (volume minimum $50$; angin minimum $1$), sehingga intersep hanya penyesuaian matematis, bukan angka bermakna fisik.
* **Pengaruh relatif:** Koefisien terstandar menunjukkan volume ($\beta = 0,856$) hampir dua kali lebih berpengaruh daripada angin ($\beta = -0,417$). Volume sendirian menjelaskan $65,05\%$ variasi $\text{PM}_{2,5}$ dan angin sendirian $9,96\%$. Gabungan keduanya menjelaskan $82,17\%$, lebih dari jumlah keduanya. Penyebabnya, angin sedikit lebih kencang saat volume tinggi ($r = 0,118$) sehingga efek penurunan oleh angin baru terlihat penuh setelah volume dikendalikan.

---

## 3. Evaluasi Model

**Tabel 3. Ukuran kecocokan model**

| Ukuran | Nilai | Makna |
| :--- | :--- | :--- |
| $R^2$ | $0,8217$ | Model menjelaskan $82,17\%$ variasi $\text{PM}_{2,5}$; $17,83\%$ oleh faktor lain |
| Adjusted $R^2$ | $0,8207$ | Nyaris sama dengan $R^2$: kedua prediktor memang berguna, bukan sekadar menambah variabel |
| RMSE (galat baku residual) | $6,788$ | Prediksi meleset sekitar $\pm 6,8$ poin $\text{PM}_{2,5}$ (MAE $5,39$) |

**Tabel 4. Tabel ANOVA regresi (Uji-F simultan)**

| Sumber | df | SS | MS | $F$ | p-value |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Regresi | 2 | $72626,77$ | $36313,39$ | $788,093$ | $8,79 \times 10^{-129}$ |
| Residual | 342 | $15758,52$ | $46,08$ | | |
| Total | 344 | $88385,30$ | | | |

**Tabel 5. Uji hipotesis model ($\alpha = 0,05$)**

| Uji | $H_0$ vs $H_1$ | Statistik | p-value | Keputusan |
| :--- | :--- | :--- | :--- | :--- |
| Uji-F (simultan) | $H_0: b_1 = b_2 = 0$<br>$H_1: \text{minimal satu } b \neq 0$ | $F(2;\; 342) = 788,093$ | $< 0,001$ | Tolak $H_0$ |
| Uji-t Volume | $H_0: b_1 = 0$<br>$H_1: b_1 \neq 0$ | $t = 37,218$ | $< 0,001$ | Tolak $H_0$ |
| Uji-t Angin | $H_0: b_2 = 0$<br>$H_1: b_2 \neq 0$ | $t = -18,122$ | $< 0,001$ | Tolak $H_0$ |

* **Interpretasi:** Model secara keseluruhan sangat berguna (Uji-F), dan masing-masing prediktor berpengaruh nyata terhadap $\text{PM}_{2,5}$ ketika prediktor lainnya dipertahankan tetap (Uji-t). Dengan nilai $p$ yang jauh di bawah $0,05$, hasil ini tidak mungkin sekadar kebetulan sampel.

---

## 4. Pemeriksaan Asumsi Residual

**Tabel 6. Hasil uji asumsi**

| Asumsi | Uji | Statistik | p-value | Kesimpulan |
| :--- | :--- | :--- | :--- | :--- |
| Normalitas residual | Shapiro-Wilk | $W = 0,9980$ | $0,953$ | Terpenuhi |
| Homoskedastisitas | Breusch-Pagan | $LM = 1,822$ ($\text{df}=2$) | $0,402$ | Terpenuhi |
| Independensi residual | Durbin-Watson | $DW = 1,927$ | – | Terpenuhi (mendekati 2) |
| Tanpa multikolinearitas | VIF | $\text{VIF} = 1,014$ (kedua prediktor) | – | Terpenuhi ($< 5$) |
| Linearitas | Plot *fitted vs residual* | Tanpa pola melengkung | – | Terpenuhi |

* **Penjelasan:**
  1. Histogram residual berbentuk lonceng di sekitar $0$ dan titik Q-Q plot menempel pada garis diagonal; Shapiro-Wilk tidak menolak kenormalan (*skewness* $0,110$; kurtosis berlebih $-0,086$).
  2. Pada plot *fitted vs residual*, titik tersebar acak dengan lebar yang sama, tanpa bentuk corong atau lengkungan; Breusch-Pagan juga tidak menolak homoskedastisitas.
  3. Durbin-Watson mendekati $2$ (catatan: urutan data mengikuti ID observasi, bukan waktu).
  4. VIF sangat rendah. Sebagai pembanding, galat baku robust (HC3) hampir identik dengan galat baku biasa (volume $0,00219$ vs $0,00225$; angin $0,06293$ vs $0,06232$), sehingga kesimpulan uji-t tidak berubah.
* **Dampak:** Karena semua asumsi terpenuhi, nilai $p$, selang kepercayaan koefisien, dan selang prediksi pada model ini layak dipercaya.

---

## 5. Skenario "What-If" dan Prediksi

Model dipakai untuk memprediksi $\text{PM}_{2,5}$ pada skenario tertentu. Selang prediksi 95% menggambarkan rentang nilai satu pengamatan baru (lebar sekitar $\pm 13,4$ poin).

**Tabel 7. Prediksi $\text{PM}_{2,5}$ menurut skenario**

| Volume | Angin ($\text{km/jam}$) | Prediksi $\text{PM}_{2,5}$ | Selang prediksi 95% | Kategori prediksi |
| :--- | :--- | :--- | :--- | :--- |
| 300 | 10 | $32,63$ | $[19,25;\; 46,01]$ | Baik |
| 500 | 10 | $49,36$ | $[35,99;\; 62,74]$ | Sedang |
| 700 | 10 | $66,10$ | $[52,67;\; 79,54]$ | Tidak Sehat |
| 650 | 5 | $67,57$ | $[54,13;\; 81,00]$ | Tidak Sehat |

* Pengurangan 100 kendaraan menurunkan $\text{PM}_{2,5}$ rata-rata sekitar $8,37$ poin; kenaikan angin $5\text{ km/jam}$ menurunkannya sekitar $5,65$ poin.
* Pada angin $10\text{ km/jam}$ prediksi $\text{PM}_{2,5}$ melampaui ambang Tidak Sehat ($65$) saat volume sekitar $687$ kendaraan; pada angin $5\text{ km/jam}$ ambangnya turun menjadi sekitar $619$ kendaraan.
* Prediksi hanya berlaku dalam rentang data (volume $50\text{--}813$; angin $1\text{--}24,25\text{ km/jam}$). Di luar itu hasilnya ekstrapolasi dan tidak dapat dipercaya.

---

## 6. Analisis Tambahan: Model yang Diperluas

Sebagai pembanding, model diperluas dengan suhu, zona lokasi, jenis hari, dan jam sibuk (kategori diubah menjadi variabel *dummy*; pembanding: Pusat Kota, Akhir Pekan, Jam Sibuk = Tidak). Variabel `Status_Udara` sengaja tidak dimasukkan karena diturunkan langsung dari $\text{PM}_{2,5}$ (akan menghasilkan $R^2$ palsu).

**Tabel 8. Koefisien model yang diperluas**

| Prediktor | $b$ | $t$ | p-value | Signifikan? |
| :--- | :--- | :--- | :--- | :--- |
| `Volume_Kendaraan` | $0,0775$ | $13,114$ | $< 0,001$ | Ya |
| `Kecepatan_Angin_KmJ` | $-1,1256$ | $-17,814$ | $< 0,001$ | Ya |
| `Suhu_Celcius` | $-0,1865$ | $-1,224$ | $0,222$ | Tidak |
| Zona: Kawasan Kampus (vs Pusat Kota) | $-1,7116$ | $-1,125$ | $0,261$ | Tidak |
| Zona: Pinggiran (vs Pusat Kota) | $-1,7170$ | $-0,806$ | $0,421$ | Tidak |
| Jenis hari: Hari Kerja (vs Akhir Pekan) | $1,4802$ | $1,173$ | $0,241$ | Tidak |
| Jam sibuk: Ya (vs Tidak) | $0,3835$ | $0,508$ | $0,612$ | Tidak |

**Tabel 9. Perbandingan model**

| Model | $R^2$ | Adjusted $R^2$ | AIC | Jumlah prediktor |
| :--- | :--- | :--- | :--- | :--- |
| Model 1 (Volume + Angin) | $0,8217$ | $0,8207$ | $2303,52$ | 2 |
| Model 2 (diperluas) | $0,8237$ | $0,8200$ | $2309,63$ | 7 |

* **Interpretasi:** Menambah lima variabel nyaris tidak meningkatkan $R^2$ ($0,8217$ menjadi $0,8237$), $\text{Adjusted } R^2$ justru turun sedikit, dan AIC lebih besar. Jadi Model 1 lebih hemat dan lebih baik, sehingga tetap menjadi model utama. Yang penting, setelah volume dan angin diperhitungkan, zona, jenis hari, dan jam sibuk tidak lagi memberi tambahan pengaruh. Ini konsisten dengan data: rata-rata volume kendaraan di Pusat Kota adalah $560,4$, jauh di atas Kawasan Kampus ($347,3$) dan Pinggiran ($245,6$); volume hari kerja ($461,6$) juga jauh di atas akhir pekan ($302,3$). Perbedaan $\text{PM}_{2,5}$ antar zona dan antar jenis hari pada Progres 3 tampaknya sebagian besar terjadi melalui volume kendaraan. Hal ini adalah dugaan yang konsisten dengan data, bukan pembuktian sebab-akibat.

---

## 7. Kesimpulan dan Rekomendasi

### Kesimpulan Strategis
1. **Intensitas lalu lintas adalah pengungkit utama kualitas udara:** volume kendaraan menjelaskan mayoritas variasi $\text{PM}_{2,5}$ ($r = 0,807$; $65\%$ variasi sendirian), dan model dua prediktor menjelaskan $82,2\%$.
2. **Angin berperan sebagai faktor pembersih alami:** kualitas udara paling berisiko saat volume tinggi bertemu angin lemah.
3. **Masalah terkonsentrasi di Pusat Kota dan hari kerja:** 26 dari 27 pengamatan Tidak Sehat terjadi di Pusat Kota (Progres 3), dan $\text{PM}_{2,5}$ hari kerja rata-rata $13,77$ poin lebih tinggi daripada akhir pekan.
4. **Jam sibuk bukan penentu tersendiri:** (Chi-Square $p = 0,456$; koefisien jam sibuk tidak signifikan di model diperluas). Yang menentukan adalah total volume kendaraan.

### Rekomendasi Konkret

| # | Temuan dan bukti | Rekomendasi | Pelaksana, lokasi, waktu | Indikator keberhasilan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Volume adalah penentu utama: $b_1 = 0,0837$ ($+100$ kendaraan $= +8,37$ poin $\text{PM}_{2,5}$), $r = 0,807$. Pusat Kota memiliki volume rata-rata $560$ dan memuat 26 dari 27 kasus Tidak Sehat. | Uji coba pengurangan volume kendaraan di Pusat Kota: rekayasa dan pembatasan akses kendaraan, *park & ride*, penguatan angkutan umum. Target awal: turun $\ge 100$ kendaraan (perkiraan $\text{PM}_{2,5}$ turun $\approx 8$ poin). | Dinas Perhubungan bersama Dinas Lingkungan Hidup; Pusat Kota; mulai dengan periode uji 3 bulan pada hari kerja. | Volume rata-rata Pusat Kota turun $\ge 100$; $\text{PM}_{2,5}$ rata-rata turun $\approx 8$ poin; proporsi Tidak Sehat di Pusat Kota turun dari $19,1\%$. |
| 2 | Angin menurunkan $\text{PM}_{2,5}$ ($b_2 = -1,13$ per $\text{km/jam}$). Prediksi melewati $65$ saat volume $\approx 619$ (angin $5$) atau $\approx 687$ (angin $10$); skenario volume $650$ dan angin $5$ menghasilkan $67,6$. | Bangun sistem peringatan dini berbasis volume dan angin *real-time*: peringatan waspada saat volume $\ge 600$, peringatan Tidak Sehat saat volume $\ge 650$ dan angin $\le 5\text{ km/jam}$, terapkan pembatasan sementara saat peringatan aktif. | Dinas Lingkungan Hidup dan operator pemantauan; stasiun Pusat Kota; operasional harian, prioritas hari kerja. | Persentase kejadian $\text{PM}_{2,5} > 65$ yang didahului peringatan (target $\ge 80\%$); tingkat peringatan keliru. |
| 3 | Jam sibuk tidak berkaitan dengan status udara ($\chi^2 p = 0,456$; $V = 0,067$) dan tidak signifikan di model diperluas ($p = 0,612$). $\text{PM}_{2,5}$ hari kerja $13,77$ poin lebih tinggi; volume hari kerja $462$ vs $302$ akhir pekan. | Arahkan kebijakan pada total volume harian di hari kerja (misalnya kerja fleksibel atau jarak jauh, kampanye transportasi bersama), bukan hanya pembatasan jam puncak. | Dinas Perhubungan, kampus, dan perusahaan di Pusat Kota; seluruh hari kerja; evaluasi triwulanan. | Selisih $\text{PM}_{2,5}$ hari kerja vs akhir pekan menyempit dari $13,77$ poin; volume hari kerja turun. |
| 4 | Model baru menjelaskan $82,2\%$ variasi; $17,8\%$ belum dijelaskan. Ada 2 baris data salah input; tanggal dan lokasi stasiun tidak tercatat. | Perkuat pencatatan: waktu dan ID stasiun, validasi otomatis status vs nilai $\text{PM}_{2,5}$, tambahan variabel (kelembapan, arah angin, curah hujan, konstruksi), lalu validasi model pada data baru. | Tim pemantauan data; seluruh stasiun; mulai pada siklus pengumpulan berikutnya, evaluasi kuartalan. | $0$ baris tidak konsisten; $\text{Adjusted } R^2$ pada data baru $\ge 0,80$. |

### Keterbatasan
1. Data observasional: koefisien menyatakan asosiasi. Meskipun ada dasar ilmiah bahwa emisi kendaraan menaikkan $\text{PM}_{2,5}$, data ini tidak membuktikan sebab-akibat.
2. Data tidak memuat waktu pengamatan; pemeriksaan Durbin-Watson hanya mengikuti urutan ID, dan independensi antar-observasi belum dapat dipastikan.
3. Kecepatan angin 15 nilai di-*winsorize* ke $24,25\text{ km/jam}$ (Progres 1), sehingga estimasi pengaruh angin kuat bersifat konservatif.
4. Model berlaku hanya pada rentang data (volume $50\text{--}813$; angin $1\text{--}24,25\text{ km/jam}$); prediksi di luar rentang adalah ekstrapolasi.
5. Perkiraan dampak kebijakan (misalnya $-100$ kendaraan $\approx -8,37$ poin) mengasumsikan hubungan yang sama berlaku bila intervensi dilakukan; hasil nyata perlu dievaluasi lewat uji coba.

### Daftar Keluaran Progres 4
* **Notebook:** `notebooks/03_Regression_Modeling.ipynb`
* **Tabel:** matriks korelasi dan p-value, koefisien dan ringkasan regresi, uji asumsi, VIF, skenario prediksi, perbandingan model (`outputs/tables/`).
* **Grafik:** heatmap korelasi, scatter plot dengan garis tren, diagnostik residual (`outputs/figures/`).
* **Draf laporan:** `reports/draft/04_kesimpulan_dan_rekomendasi.md`.