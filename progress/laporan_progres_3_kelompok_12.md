# LAPORAN PROGRES 3
**Proyek Case-Based Learning Statistika dan Probabilitas**  
**Kualitas Udara dan Mobilitas Perkotaan**

| Informasi Proyek | Detail |
| :--- | :--- |
| **Judul Proyek** | Kualitas Udara dan Mobilitas Perkotaan |
| **Nomor Kelompok** | Kelompok 12 \| Tema: B (Kualitas Udara & Mobilitas Perkotaan) |
| **Nama File Data** | `Kelompok_12_Tema_B_Kualitas_Udara.csv` (350 observasi, 9 kolom) |
| **Cakupan Laporan** | Progres 3 (Inferensi Statistik, $\alpha = 0,05$) |
| **Perangkat Lunak** | Python (`pandas`, `SciPy`, `matplotlib`, `seaborn`) pada Google Colab; kode di folder `notebooks/` |

---

## Pernyataan Kontribusi Anggota

| No | Nama Lengkap – NIM | Peran | Kontribusi | TTD |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Azhar Faturrahman - 257006111023 | Project Lead | 20% | |
| 2 | Fakhir Muhammad Sami - 257006111057 | Data Engineer | 10% | |
| 3 | Rafli Adriana Saputra - 257006111004 | Probability & Inference Analyst | 40% | |
| 4 | Muhammad Alfarizi Hudmawan - 257006111085 | Regression & Modeling Analyst | 10% | |
| 5 | Salman Alfarisy Isnurdian - 257006111031 | Data Visualizer & Editor | 10% | |
| 6 | Rizky Haviz - 257006111024 | Technical Writer & Presentation Lead | 10% | |

*Total kontribusi harus 100% dan mencerminkan kerja sebenarnya. Nama, NIM, persentase, dan tanda tangan diisi oleh anggota kelompok.*

---

## Ringkasan Eksekutif Progres 3

Laporan ini merangkum tahap ketiga analisis data kualitas udara dan mobilitas perkotaan Kelompok 12 (**Inferensi Statistik, $\alpha = 0,05$**). Seluruh angka dihitung dari dataset bersih resmi (`data/Kelompok_12_data_bersih.csv`, $N=345$) dan dapat ditelusuri ke notebook serta berkas di folder `outputs/`.

* **Inferensi (Progres 3):** CI 95% rata-rata $\text{PM}_{2,5}$ adalah $[40,15;\; 43,54]$. $\text{PM}_{2,5}$ pada hari kerja ($46,48$) lebih tinggi daripada akhir pekan ($32,70$), dan ketiga zona berbeda nyata (Pusat Kota $53,90$; Kawasan Kampus $37,48$; Pinggiran $28,27$). Status udara tidak terbukti berkaitan dengan jam sibuk ($\chi^2 = 1,569$, $p = 0,456$).
* **Catatan Penting:** Variasi $\text{PM}_{2,5}$ lebih banyak dijelaskan oleh zona lokasi ($\eta^2 = 0,416$) daripada oleh jam sibuk. Seluruh temuan bersifat asosiasi dari data observasional, bukan bukti sebab-akibat.

---

## Progres 3: Inferensi Statistik

* **Kelompok / Tema:** Kelompok 12 - Tema B: Kualitas Udara & Mobilitas Perkotaan
* **Penanggung Jawab:** Probability & Inference Analyst (angka) dan Technical Writer & Presentation Lead (interpretasi)
* **Notebook:** `02b_Inference_Uji_Hipotesis.ipynb`
* **Taraf Signifikansi:** $\alpha = 0,05$; data: `Kelompok_12_data_bersih.csv` ($N = 345$)

### 1. Selang Kepercayaan (*Confidence Interval*) 95%

* **Rata-rata $\text{PM}_{2,5}$:** Dengan $n = 345$, rata-rata $41,85$, dan $s = 16,03$, galat baku $SE = s/\sqrt{n} = 0,863$. Nilai $t$ kritis ($\text{df} = 344$) adalah $1,967$, sehingga $\text{CI} = 41,85 \pm 1,967 \times 0,863$.
* **Proporsi Tidak Sehat:** $\hat{p} = 27/345 = 0,0783$. Syarat pendekatan Normal terpenuhi ($n\hat{p} = 27 \ge 5$ dan $n(1 - \hat{p}) = 318 \ge 5$). Selain metode Wald, metode Wilson dicantumkan sebagai pembanding karena lebih akurat untuk proporsi kecil.

**Tabel 11. Selang kepercayaan 95%**

| Parameter | Estimasi | Batas bawah | Batas atas | Metode |
| :--- | :--- | :--- | :--- | :--- |
| Rata-rata Indeks PM25 | $41,85$ | $40,15$ | $43,54$ | t-interval |
| Proporsi Tidak Sehat | $7,83\%$ | $4,99\%$ | $10,66\%$ | Wald (Normal) |
| Proporsi Tidak Sehat | $7,83\%$ | $5,43\%$ | $11,15\%$ | Wilson (pembanding) |

* **Interpretasi:** Dengan tingkat kepercayaan 95%, rata-rata $\text{PM}_{2,5}$ populasi diperkirakan berada di antara $40,15$ dan $43,54$. Artinya, bila pengambilan sampel diulang berkali-kali, sekitar 95% selang yang dibentuk akan memuat rata-rata sebenarnya. Batas atas $43,54$ jauh di bawah ambang Tidak Sehat ($65$), sehingga rata-rata kualitas udara berada pada kategori Sedang meskipun ada lonjakan pada waktu atau zona tertentu. Proporsi pengamatan Tidak Sehat di populasi diperkirakan $4,99\%$ hingga $10,66\%$ (Wald), atau $5,43\%$ hingga $11,15\%$ (Wilson); kedua metode memberi kesimpulan yang sama.

### 2. Two-Sample Independent t-Test: Hari Kerja vs Akhir Pekan

**Tabel 12. Statistik deskriptif `Indeks_PM25` menurut jenis hari**

| Kelompok | $n$ | Mean | SD |
| :--- | :--- | :--- | :--- |
| Hari Kerja | 229 | $46,48$ | $14,65$ |
| Akhir Pekan | 116 | $32,70$ | $14,71$ |

Uji Levene menghasilkan $p = 0,843$ ($\ge 0,05$) sehingga varians kedua kelompok dianggap sama dan dipakai *t-test* dengan varians gabungan (*pooled*).

**Tabel 13. Ringkasan hasil t-test independen**

| Komponen | Keterangan / Hasil |
| :--- | :--- |
| $H_0$ | $\mu_{\text{Hari Kerja}} = \mu_{\text{Akhir Pekan}}$ (rata-rata `Indeks_PM25` sama pada hari kerja dan akhir pekan) |
| $H_1$ | $\mu_{\text{Hari Kerja}} \neq \mu_{\text{Akhir Pekan}}$ (rata-rata `Indeks_PM25` berbeda) |
| **Statistik uji** | $t = 8,239$ ($\text{df} = 343$); selisih rata-rata $= 13,77$ poin; CI 95% selisih $[10,48;\; 17,06]$ |
| **p-value** | $3,70 \times 10^{-15}$ |
| **Keputusan ($\alpha = 0,05$)** | **Tolak** $H_0$ ($p < 0,05$) |
| **Ukuran efek** | Cohen's $d = 0,94$ (efek besar) |
| **Uji pembanding** | Welch: $t = 8,228$; $\text{df} = 230,3$; $p = 1,40 \times 10^{-14}$. Mann-Whitney U: $p = 1,20 \times 10^{-13}$. Kesimpulan sama. |
| **Interpretasi sehari-hari** | Udara pada hari kerja rata-rata $13,77$ poin $\text{PM}_{2,5}$ lebih kotor daripada akhir pekan ($46,48$ vs $32,70$). Perbedaan sebesar ini tidak mungkin sekadar kebetulan sampel, dan tergolong besar. Kemungkinan terkait aktivitas harian yang lebih padat pada hari kerja. |

### 3. One-Way ANOVA: Tiga Zona Lokasi

**Tabel 14. Statistik deskriptif `Indeks_PM25` menurut zona**

| Zona | $n$ | Mean | SD |
| :--- | :--- | :--- | :--- |
| Pusat Kota | 136 | $53,90$ | $12,88$ |
| Kawasan Kampus | 130 | $37,48$ | $11,89$ |
| Pinggiran | 79 | $28,27$ | $11,86$ |

Uji Levene antar zona menghasilkan $p = 0,906$ ($\ge 0,05$), sehingga asumsi kesamaan varians terpenuhi dan ANOVA layak dipakai.

**Tabel 15. Tabel ANOVA**

| Sumber | df | SS | MS | $F$ | p-value |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Antar zona | 2 | $36790,91$ | $18395,46$ | $121,937$ | $1,06 \times 10^{-40}$ |
| Dalam zona | 342 | $51594,38$ | $150,86$ | | |
| Total | 344 | $88385,30$ | | | |

**Tabel 16. Ringkasan hasil One-Way ANOVA**

| Komponen | Keterangan / Hasil |
| :--- | :--- |
| $H_0$ | $\mu_{\text{Pusat Kota}} = \mu_{\text{Kawasan Kampus}} = \mu_{\text{Pinggiran}}$ (rata-rata `Indeks_PM25` sama di ketiga zona) |
| $H_1$ | Minimal satu zona memiliki rata-rata `Indeks_PM25` yang berbeda |
| **Statistik uji** | $F(2, 342) = 121,937$; $\eta^2 = 0,416$ |
| **p-value** | $1,06 \times 10^{-40}$ |
| **Keputusan ($\alpha = 0,05$)** | **Tolak** $H_0$ ($p < 0,05$), lanjut uji Post-Hoc Tukey |
| **Uji pembanding** | Kruskal-Wallis: $H = 150,86$; $p = 1,75 \times 10^{-33}$. Kesimpulan sama. |
| **Interpretasi sehari-hari** | Tingkat polusi memang berbeda antar zona. Zona menjelaskan sekitar $41,6\%$ variasi $\text{PM}_{2,5}$, yang tergolong efek sangat besar. Pusat Kota paling kotor ($53,90$) dan Pinggiran paling bersih ($28,27$). |

**Tabel 17. Uji lanjut Post-Hoc Tukey HSD**

| Pasangan zona | Selisih rata-rata | CI 95% selisih | p-adj | Keputusan |
| :--- | :--- | :--- | :--- | :--- |
| Pusat Kota - Kawasan Kampus | $16,42$ | $[12,87;\; 19,96]$ | $< 0,001$ | Berbeda |
| Pusat Kota - Pinggiran | $25,63$ | $[21,54;\; 29,72]$ | $< 0,001$ | Berbeda |
| Kawasan Kampus - Pinggiran | $9,21$ | $[5,09;\; 13,34]$ | $< 0,001$ | Berbeda |

Ketiga pasangan zona berbeda signifikan (p-adj terkecil untuk pasangan Kampus-Pinggiran pun hanya $7,7 \times 10^{-7}$). Urutan tingkat polusi dari tertinggi ke terendah adalah $\text{Pusat Kota} > \text{Kawasan Kampus} > \text{Pinggiran}$, dan setiap tingkatan terpisah jelas.

### 4. Chi-Square Test of Independence: `Status_Udara` $\times$ `Jam_Sibuk`

**Tabel 18. Frekuensi observasi ($O$)**

| Status_Udara | Jam sibuk: Tidak | Jam sibuk: Ya | Total |
| :--- | :--- | :--- | :--- |
| Baik | 81 | 45 | 126 |
| Sedang | 111 | 81 | 192 |
| Tidak Sehat | 15 | 12 | 27 |
| **Total** | **207** | **138** | **345** |

*(Catatan: Posisi kolom "Tidak" [207] dan "Ya" [138] disesuaikan dengan grafik Gambar 11 dan Tabel 19).*

**Tabel 19. Frekuensi ekspektasi ($E$) jika $H_0$ benar**

| Status_Udara | Jam sibuk: Tidak | Jam sibuk: Ya | Total |
| :--- | :--- | :--- | :--- |
| Baik | $75,60$ | $50,40$ | 126 |
| Sedang | $115,20$ | $76,80$ | 192 |
| Tidak Sehat | $16,20$ | $10,80$ | 27 |
| **Total** | **207** | **138** | **345** |

Syarat uji terpenuhi: seluruh frekuensi ekspektasi $\ge 5$ (nilai terkecil $10,80$). Persentase status udara pada jam non-sibuk vs jam sibuk: Baik $39,1\%$ vs $32,6\%$; Sedang $53,6\%$ vs $58,7\%$; Tidak Sehat $7,2\%$ vs $8,7\%$.

**Tabel 20. Ringkasan hasil Chi-Square**

| Komponen | Keterangan / Hasil |
| :--- | :--- |
| $H_0$ | `Status_Udara` independen (tidak berkaitan) dengan `Jam_Sibuk` |
| $H_1$ | `Status_Udara` dan `Jam_Sibuk` berkaitan (dependen) |
| **Statistik uji** | $\chi^2 = 1,569$ ($\text{df} = 2$); nilai kritis $\chi^2_{0,05; 2} = 5,991$; Cramér's $V = 0,067$ |
| **p-value** | $0,456$ |
| **Keputusan ($\alpha = 0,05$)** | **Gagal tolak** $H_0$ ($p \ge 0,05$) |
| **Interpretasi sehari-hari** | Data tidak cukup kuat untuk menyimpulkan bahwa jam sibuk memengaruhi status udara. Frekuensi observasi sangat dekat dengan ekspektasi, dan keterkaitannya sangat lemah ($V = 0,067$). Ini bukan bukti bahwa keduanya pasti tidak berhubungan, hanya bahwa data ini tidak menunjukkan hubungan yang nyata. |

* **Analisis tambahan (pembanding spasial):** `Status_Udara` $\times$ `Zona_Lokasi` menghasilkan $\chi^2 = 112,10$ ($\text{df} = 4$; $p = 2,59 \times 10^{-23}$), dengan seluruh frekuensi ekspektasi $\ge 5$ (terkecil $6,18$). Hubungannya sangat kuat: dari 27 pengamatan Tidak Sehat, 26 berada di Pusat Kota. Jadi status udara berkaitan erat dengan lokasi, tetapi tidak dengan jam sibuk.

### 5. Ringkasan Tiga Uji Hipotesis

**Tabel 21. Rekapitulasi uji hipotesis ($\alpha = 0,05$)**

| Uji | Statistik | p-value | Keputusan | Ukuran efek |
| :--- | :--- | :--- | :--- | :--- |
| t-test independen (Hari Kerja vs Akhir Pekan) | $t(343) = 8,239$ | $3,70 \times 10^{-15}$ | Tolak $H_0$ | $d = 0,94$ |
| One-Way ANOVA (3 zona) | $F(2, 342) = 121,937$ | $1,06 \times 10^{-40}$ | Tolak $H_0$ | $\eta^2 = 0,416$ |
| Chi-Square (Status $\times$ Jam Sibuk) | $\chi^2(2) = 1,569$ | $0,456$ | Gagal tolak $H_0$ | $V = 0,067$ |

### 6. Keterbatasan dan Catatan Metodologis

1. Data bersifat observasional; hasil menunjukkan asosiasi, bukan sebab-akibat. Tanggal, lokasi stasiun, dan alat ukur tidak terdokumentasi, sehingga independensi antar-observasi dan representativitas sampel belum dapat dipastikan.
2. Kenormalan $\text{PM}_{2,5}$ ditolak tipis oleh Shapiro-Wilk ($p = 0,040$). Dengan sampel besar dan hasil yang konsisten pada uji non-parametrik (Mann-Whitney dan Kruskal-Wallis), kesimpulan uji-t dan ANOVA tetap kuat.
3. Ketiga uji memakai $\alpha = 0,05$ tanpa koreksi perbandingan ganda. Dua uji pertama memiliki p-value yang sangat kecil sehingga tidak berubah dengan koreksi apa pun; uji ketiga tidak signifikan.
4. Zona dan jenis hari dapat saling berkaitan; pengaruh keduanya (bersama volume kendaraan dan angin) akan dinilai bersamaan dalam model regresi pada Progres 4.

### Daftar Keluaran Progres 3
* **Notebook:** `notebooks/02b_Inference_Uji_Hipotesis.ipynb`
* **Tabel:** `outputs/tables/03_confidence_interval`, `03_ttest_hasil`, `03_anova_hasil`, `03_tukey_hasil`, `03_chi2_observasi`, `03_chi2_ekspektasi`, `03_chi2_hasil`, `03_ringkasan_uji_hipotesis` (`.csv`)
* **Grafik:** `outputs/figures/03_ttest_boxplot.png`, `03_anova_boxplot.png`, `03_chi2_observasi_vs_ekspektasi.png`
* **Draf laporan:** `reports/draft/03_interpretasi_hasil_per_uji.md` (Bagian CI dan tiga uji)