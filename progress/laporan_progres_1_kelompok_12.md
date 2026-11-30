# LAPORAN PROGRES 1
**Proyek Case-Based Learning Statistika dan Probabilitas**  
**Kualitas Udara dan Mobilitas Perkotaan**

| Informasi Proyek | Detail |
| :--- | :--- |
| **Judul Proyek** | Kualitas Udara dan Mobilitas Perkotaan |
| **Nomor Kelompok** | Kelompok 12 \| Tema: B (Kualitas Udara & Mobilitas Perkotaan) |
| **Nama File Data** | `Kelompok_12_Tema_B_Kualitas_Udara.csv` (350 observasi, 9 kolom) |
| **Cakupan Laporan** | Progres 1 (Eksplorasi Awal dan Pembersihan Data) |
| **Perangkat Lunak** | Python (`pandas`, `SciPy`, `matplotlib`, `seaborn`) pada Google Colab; kode di folder `notebooks/` |

---

## Pernyataan Kontribusi Anggota

| No | Nama Lengkap – NIM | Peran | Kontribusi | TTD |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Azhar Faturrahman - 257006111023 | Project Lead | 20% | |
| 2 | Fakhir Muhammad Sami - 257006111057 | Data Engineer | 10% | |
| 3 | Rafli Adriana Saputra - 257006111004 | Probability & Inference Analyst | 10% | |
| 4 | Muhammad Alfarizi Hudmawan - 257006111085 | Regression & Modeling Analyst | 20% | |
| 5 | Salman Alfarisy Isnurdian - 257006111031 | Data Visualizer & Editor | 20% | |
| 6 | Rizky Haviz - 257006111024 | Technical Writer & Presentation Lead | 20% | |

*Total kontribusi harus 100% dan mencerminkan kerja sebenarnya. Nama, NIM, persentase, dan tanda tangan diisi oleh anggota kelompok.*

---

## Ringkasan Eksekutif Progres 1

Laporan ini merangkum tahap pertama analisis data kualitas udara dan mobilitas perkotaan Kelompok 12 (**Eksplorasi Awal dan Pembersihan Data**). Seluruh angka dihitung dari dataset bersih resmi (`data/Kelompok_12_data_bersih.csv`, $N=345$) dan dapat ditelusuri ke notebook serta berkas di folder `outputs/`.

* **Data (Progres 1):** Dari 350 observasi mentah, 3 baris dihapus karena `Indeks_PM25` kosong dan 2 baris dihapus karena `Status_Udara` bertentangan dengan nilai $\text{PM}_{2,5}$-nya, sehingga tersisa 345 observasi. Tiga sel kosong pada kecepatan angin diisi median ($8,80$); 15 nilai angin dan 2 nilai suhu di luar pagar IQR di-*winsorize*.
* **Catatan Penting:** Variasi $\text{PM}_{2,5}$ lebih banyak dijelaskan oleh zona lokasi ($\eta^2 = 0,416$) daripada oleh jam sibuk. Seluruh temuan bersifat asosiasi dari data observasional, bukan bukti sebab-akibat.

---

## Progres 1: Eksplorasi Awal dan Pembersihan Data

* **Kelompok / Tema:** Kelompok 12 - Tema B: Kualitas Udara & Mobilitas Perkotaan
* **Penanggung Jawab:** Project Lead & Data Engineer (grafik deskriptif: Data Visualizer & Editor)
* **Notebook:** `00_Kenalan_Dengan_Data.ipynb`, `01_Data_Engineer.ipynb`

### 1. Koordinasi Tim dan Perumusan Masalah

Pada tahap awal, struktur repositori kerja disiapkan dan enam peran dibagikan kepada anggota kelompok. Empat pertanyaan riset Tema B dirumuskan sebagai acuan seluruh analisis:
1. **Uji-t:** Apakah rata-rata `Indeks_PM25` berbeda antara Hari Kerja dan Akhir Pekan?
2. **ANOVA:** Apakah rata-rata `Indeks_PM25` berbeda di ketiga `Zona_Lokasi`?
3. **Chi-Square & Peluang:** Apakah `Status_Udara` berkaitan dengan `Jam_Sibuk`? Hitung $P(\text{Tidak Sehat} \mid \text{Jam Sibuk})$.
4. **Regresi:** Bagaimana pengaruh `Volume_Kendaraan` dan `Kecepatan_Angin_KmJ` terhadap `Indeks_PM25`? (dikerjakan pada Progres 4).

### 2. Skala Pengukuran Variabel

Setiap kolom diklasifikasikan menurut skala ukurnya agar ringkasan dan uji statistik yang dipilih sesuai dengan sifat data.

**Tabel 1. Skala pengukuran seluruh kolom**

| Kolom | Skala | Alasan |
| :--- | :--- | :--- |
| `ID_Observasi` | Nominal | Hanya label pengenal baris; tidak ada urutan atau hitungan |
| `Zona_Lokasi` | Nominal | 3 kategori nama tempat tanpa urutan |
| `Jenis_Hari` | Nominal | 2 kategori tanpa urutan (biner) |
| `Jam_Sibuk` | Nominal | Ya/Tidak tanpa urutan (biner) |
| `Volume_Kendaraan` | Rasio | Hasil hitungan; $0$ kendaraan berarti benar-benar tidak ada kendaraan |
| `Kecepatan_Angin_KmJ` | Rasio | Ukuran fisik; $0\text{ km/jam}$ berarti tidak ada angin |
| `Suhu_Celcius` | Interval | Nol derajat Celcius bersifat sembarang (bukan "tidak ada suhu"); $20^\circ\text{C}$ bukan "dua kali" $10^\circ\text{C}$ |
| `Indeks_PM25` | Rasio | Konsentrasi partikel; $0$ berarti tidak ada partikel |
| `Status_Udara` | Ordinal | Ada urutan $\text{Baik} < \text{Sedang} < \text{Tidak Sehat}$, tetapi jarak antar kelas tidak sama |

### 3. Penanganan Data Hilang (*Missing Values*)

Pemeriksaan kelengkapan menemukan 6 sel kosong pada 6 baris yang berbeda (masing-masing $0,86\%$ dari 350 baris untuk kolom terkait). Tujuh kolom lainnya lengkap.

**Tabel 2. Rekapitulasi data hilang dan penanganannya**

| Kolom | Jumlah kosong | Persentase | Penanganan |
| :--- | :--- | :--- | :--- |
| `Kecepatan_Angin_KmJ` | 3 | $0,86\%$ | Imputasi median ($8,80$) |
| `Indeks_PM25` | 3 | $0,86\%$ | Hapus baris |
| 7 kolom lainnya | 0 | $0,00\%$ | Tidak perlu penanganan |

**Alasan statistik:**
1. `Indeks_PM25` adalah variabel utama sekaligus respons regresi, dan `Status_Udara` diturunkan langsung darinya. Mengisi nilai $\text{PM}_{2,5}$ dengan angka rekaan akan mencemari semua uji, sedangkan menghapus 3 baris ($0,86\%$) hanya sedikit mengurangi informasi.
2. Kecepatan angin bersifat miring ke kanan (*skewness* data mentah $1,24$; rata-rata $10,05 > \text{median } 8,70$), sehingga median lebih tahan terhadap nilai ekstrem dan dipilih sebagai pengganti. Median yang dipakai ($8,80$) dihitung setelah baris $\text{PM}_{2,5}$ kosong dihapus.

### 4. Pemeriksaan Konsistensi `Status_Udara`

Dari pola data, `Status_Udara` mengikuti ambang `Indeks_PM25`: **Baik** ($\le 35$), **Sedang** ($> 35$ hingga $65$), dan **Tidak Sehat** ($> 65$). Pemeriksaan silang menemukan 2 baris yang bertentangan dengan aturan tersebut:

| ID Observasi | Zona | Indeks PM25 | Status tercatat | Status seharusnya |
| :--- | :--- | :--- | :--- | :--- |
| `OBS-12-0121` | Pinggiran | $280,5$ | Baik | Tidak Sehat |
| `OBS-12-0315` | Pusat Kota | $245,0$ | Sedang | Tidak Sehat |

Kedua baris dihapus karena label dan nilai saling bertentangan, yang mengindikasikan salah input. Nilainya juga tidak masuk akal: maksimum $\text{PM}_{2,5}$ pada seluruh pengamatan berstatus Tidak Sehat yang valid hanya $77,9$. Setelah penghapusan ini, jumlah baris menjadi $345$.

### 5. Deteksi dan Penanganan Pencilan (*Outlier*) dengan Pagar IQR

Pencilan didefinisikan sebagai nilai di luar batas $Q_1 - 1,5 \times \text{IQR}$ dan $Q_3 + 1,5 \times \text{IQR}$. Perhitungan dilakukan pada data sebelum penanganan pencilan ($347$ baris, yaitu data mentah tanpa baris $\text{PM}_{2,5}$ kosong).

**Tabel 3. Batas pagar IQR dan jumlah pencilan ($n = 347$)**

| Variabel | $Q_1$ | $Q_3$ | IQR | Batas bawah | Batas atas | Jumlah outlier |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Volume_Kendaraan` | $289,50$ | $532,50$ | $243,00$ | $-75,00$ | $897,00$ | 0 |
| `Kecepatan_Angin_KmJ` | $5,50$ | $13,00$ | $7,50$ | $-5,75$ | $24,25$ | 15 |
| `Suhu_Celcius` | $27,05$ | $30,30$ | $3,25$ | $22,18$ | $35,17$ | 2 |
| `Indeks_PM25` | $29,90$ | $54,15$ | $24,25$ | $-6,48$ | $90,52$ | 2 |

**Tabel 4. Keputusan penanganan pencilan per variabel**

| Variabel | Outlier | Tindakan | Alasan |
| :--- | :--- | :--- | :--- |
| `Volume_Kendaraan` | 0 | Tidak ada tindakan | Seluruh nilai berada di dalam pagar. |
| `Kecepatan_Angin_KmJ` | 15 | *Winsorizing* ke batas atas $24,25$ | Angin kencang masuk akal secara fisik, sehingga baris dipertahankan; nilai hanya dipotong agar tidak menarik ekor distribusi. |
| `Suhu_Celcius` | 2 | *Winsorizing* ke $[22,18;\; 35,17]$ | Dua nilai ekstrem ($21,0$ dan $35,6$) dipotong; ukuran sampel tidak berubah. |
| `Indeks_PM25` | 2 | Dihapus (lihat bagian 4) | Kedua pencilan ($280,5$ dan $245,0$) adalah dua baris dengan status tidak konsisten. Setelah dihapus, tidak ada pencilan $\text{PM}_{2,5}$ yang tersisa (0). |

*(Catatan Visual - Gambar 1 & Gambar 2: Pada boxplot sebelum penanganan outlier tampak titik di luar pagar pada kecepatan angin [15 titik], suhu [2 titik], dan $\text{PM}_{2,5}$ [2 titik di atas 240]. Sesudah penanganan outlier, seluruh titik tersebut hilang dan sebaran tiap variabel menjadi kompak).*

### 6. Perbandingan Sebelum dan Sesudah Pembersihan

**Tabel 5. Ringkasan variabel numerik sebelum $\rightarrow$ sesudah pembersihan**

| Variabel | $n$ | Mean | SD | Min | Maks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `Volume_Kendaraan` | $347 \rightarrow 345$ | $408,24 \rightarrow 408,04$ | $164,17 \rightarrow 163,90$ | $50,0 \rightarrow 50,0$ | $813,0 \rightarrow 813,0$ |
| `Kecepatan_Angin_KmJ` | $347 \rightarrow 345$ | $10,08 \rightarrow 9,84$ | $6,47 \rightarrow 5,91$ | $1,0 \rightarrow 1,0$ | $35,0 \rightarrow 24,25$ |
| `Suhu_Celcius` | $347 \rightarrow 345$ | $28,67 \rightarrow 28,67$ | $2,43 \rightarrow 2,42$ | $21,0 \rightarrow 22,18$ | $35,6 \rightarrow 35,17$ |
| `Indeks_PM25` | $347 \rightarrow 345$ | $43,12 \rightarrow 41,85$ | $23,19 \rightarrow 16,03$ | $5,0 \rightarrow 5,0$ | $280,5 \rightarrow 77,9$ |

Dampak terbesar terjadi pada `Indeks_PM25`: simpangan baku turun dari $23,19$ menjadi $16,03$ hanya karena dua baris salah input dihapus. Variabel lain nyaris tidak berubah, sehingga pembersihan tidak mengubah karakter data.  
Alur jumlah baris: $350 \text{ (mentah)} \rightarrow 347 \text{ (hapus 3 baris }\text{PM}_{2,5}\text{ kosong)} \rightarrow 345 \text{ (hapus 2 baris status tidak konsisten)}$. Dataset akhir disimpan sebagai `data/Kelompok_12_data_bersih.csv` tanpa nilai kosong.

### 7. Statistika Deskriptif dan Visualisasi Eksplorasi

**Tabel 6. Statistika deskriptif data bersih ($N = 345$)**

| Variabel | Mean | Median | Modus | SD | Varians | IQR | Skewness |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Volume_Kendaraan` | $408,04$ | $403,00$ | $50,00$ | $163,90$ | $26862,12$ | $240,00$ | $0,016$ |
| `Kecepatan_Angin_KmJ` | $9,84$ | $8,80$ | $24,25$ | $5,91$ | $34,97$ | $7,40$ | $0,870$ |
| `Suhu_Celcius` | $28,67$ | $28,60$ | $27,70$ | $2,42$ | $5,87$ | $3,30$ | $0,122$ |
| `Indeks_PM25` | $41,85$ | $42,90$ | $5,00$ | $16,03$ | $256,93$ | $24,10$ | $-0,068$ |

* **Catatan modus:** Pada variabel kontinu, modus kurang informatif karena nilainya jarang berulang. Modus $\text{PM}_{2,5}$ ($5,00$) hanya muncul 5 kali, modus volume ($50$) hanya 3 kali, sedangkan modus angin ($24,25$) adalah 15 nilai hasil *winsorizing*. Mean dan median lebih layak dipakai sebagai ukuran pemusatan.
* **Pola yang terbaca:** $\text{PM}_{2,5}$ hampir simetris ($\text{mean } 41,85 \approx \text{median } 42,90$; $\text{skewness } -0,068$), volume kendaraan simetris ($0,016$), suhu simetris ($0,122$), sedangkan kecepatan angin masih agak miring ke kanan ($0,870$) meskipun sudah di-*winsorize*.
* **Histogram Distribusi Indeks $\text{PM}_{2,5}$ (Gambar 3):** Berbentuk lonceng yang lebar dan agak datar; sebagian besar pengamatan berada di kisaran $23\text{--}56$ dengan puncak tertinggi di sekitar $45\text{--}49$.
* **Boxplot Indeks $\text{PM}_{2,5}$ Berdasarkan Zona Lokasi (Gambar 4):** Tingkat $\text{PM}_{2,5}$ jelas berbeda antar zona: rata-rata Pusat Kota $53,90$ ($Q_1\text{--}Q_3 = 47,2\text{--}61,5$; median $55,2$), Kawasan Kampus $37,48$ ($29,0\text{--}46,5$; median $37,6$), dan Pinggiran $28,27$ ($21,4\text{--}36,3$; median $27,5$).
* **Grouped Bar Chart Status Udara Berdasarkan Jam Sibuk (Gambar 5):** Pada 207 pengamatan di luar jam sibuk terdapat 81 Baik, 111 Sedang, dan 15 Tidak Sehat. Pada 138 pengamatan jam sibuk terdapat 45 Baik, 81 Sedang, dan 12 Tidak Sehat.

### 8. Kesimpulan Progres 1

1. Data bersih berjumlah 345 observasi tanpa nilai kosong; seluruh keputusan pembersihan memiliki alasan statistik dan tercatat di log.
2. $\text{PM}_{2,5}$ berdistribusi mendekati simetris dengan rata-rata $41,85$, dan terlihat lebih tinggi di Pusat Kota.
3. Hasil Progres 1 menjadi dasar pemodelan probabilitas (Progres 2) dan inferensi (Progres 3).

### Daftar Keluaran Progres 1
* **Dataset bersih:** `data/Kelompok_12_data_bersih.csv`
* **Notebook:** `notebooks/00_Kenalan_Dengan_Data.ipynb` dan `notebooks/01_Data_Engineer.ipynb`
* **Tabel:** `outputs/tables/01_skala_pengukuran`, `01_missing_values`, `01_outlier_iqr`, `01_perbandingan_sebelum_sesudah` (`.csv`) dan `01_log_pembersihan.txt`
* **Grafik:** `outputs/figures/01_boxplot_sebelum.png`, `01_boxplot_sesudah.png`, `minggul_1d_histogram_pm25.png`, `minggu1_1d_boxplot_pm25_zona.png`, `minggu1_1d_grouped_bar_status_jamsibuk.png`