<div align="center">

# **Analisis Sentimen Berita dan Return Saham Emiten Indonesia**

**Pengujian hubungan indeks *Geopolitical Risk* (GPR) Indonesia dengan return bulanan 17 emiten besar di Bursa Efek Indonesia lewat regresi data panel**

<br/>

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![pandas](https://img.shields.io/badge/pandas-Data_Panel-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![NumPy](https://img.shields.io/badge/NumPy-Komputasi-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org)
[![SciPy](https://img.shields.io/badge/SciPy-Uji_Statistik-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)](https://scipy.org)
[![statsmodels](https://img.shields.io/badge/statsmodels-Regresi_OLS-2C5F8A?style=for-the-badge)](https://www.statsmodels.org)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualisasi-11557C?style=for-the-badge&logoColor=white)](https://matplotlib.org)
[![Version](https://img.shields.io/badge/Version-1.0.0-brightgreen?style=for-the-badge)](./README.md)

</div>

<br/>

## **Ringkasan Proyek**

Proyek ini menguji apakah nada pemberitaan geopolitik Indonesia berhubungan dengan return saham emiten besar di Bursa Efek Indonesia. Data bulanan yang dipakai berjalan dari Januari 2011 sampai Oktober 2026. Panel akhirnya berisi 17 emiten dan 190 bulan sehingga terdapat 3230 observasi.

Sentimen tidak berasal dari klasifikasi teks berita. Ukurannya adalah indeks GPR Indonesia milik Caldara dan Iacoviello yang mencatat proporsi artikel surat kabar tentang risiko geopolitik. Indeks ini dipakai sebagai *proxy* sentimen dengan arah dibalik supaya nilai tinggi berarti berita yang lebih tenang. Variabel yang masuk ke model adalah perubahan bulanan indeks (*spike*) yang sudah distandardisasi. Level indeks tidak dipakai karena tidak stasioner dan rawan menghasilkan *spurious regression*.

Hasil utamanya tidak mendukung satu pun hipotesis. Seluruh koefisien sentimen berada di sekitar nol dan tidak signifikan pada taraf 5%. Hasil yang signifikan hanya muncul ketika sampel dipisah menjadi dua sub-periode dan tandanya berbalik antar sub-periode.

<br/>

## **Pertanyaan Penelitian dan Hipotesis**

Berikut adalah empat hipotesis yang diuji pada taraf signifikansi 5%.

| Kode | Yang diuji | Parameter kunci | Jenis uji |
| --- | --- | --- | --- |
| H1 | Sentimen berhubungan positif dengan return pada bulan yang sama | $\beta_1$ pada regresi OLS panel gabungan | Satu arah |
| H2 | Sentimen bulan ini berhubungan dengan return bulan berikutnya | $\beta_1$ dengan return pada $t+1$ | Dua arah |
| H3 | Hubungan tetap terlihat setelah return pasar (IHSG) dikontrol | $\beta_1$ dengan tambahan $R_{m,t}$ | Dua arah |
| H4 | Sensitivitas return terhadap sentimen berbeda antar emiten | Uji Wald pada 16 koefisien interaksi sentimen dan emiten, serta $\beta_3$ pada interaksi sentimen dan dummy komoditas | Dua arah |

Hanya H1 yang diuji satu arah karena hanya H1 yang memiliki dugaan arah hubungan. Tiga hipotesis lain menanyakan ada atau tidaknya hubungan sehingga memakai uji dua arah.

<br/>

## **Dataset**

Berikut adalah tiga file pada folder `Dataset` dengan perannya masing-masing.

| File | Isi | Peran dalam analisis |
| --- | --- | --- |
| `data_gpr_export.xls` | Indeks GPR global dan 44 negara beserta versi historisnya sejak 1900 | Sumber sentimen. Kolom `GPR` dan `GPRC_IDN` yang dipakai |
| `data_yfinance.csv` | Harga penutupan harian yang sudah disesuaikan untuk 17 emiten dan IHSG (`^JKSE`) sejak Desember 2010 | *Cache* hasil unduhan `yfinance`. Unduhan dilewati bila file ini ada dan tidak kosong |
| `panel_sentiment_return.csv` | Panel 3230 baris berisi return dan sentimen beserta return pasar dan dummy komoditas | Hasil olahan yang ditulis ulang oleh notebook setelah panel terbentuk |

Ke-17 emiten dikelompokkan menurut sektor dengan rincian sebagai berikut.

| Sektor | Emiten | Dummy komoditas ($D_i$) |
| --- | --- | --- |
| Perbankan | BBCA, BBRI, BMRI, BBNI | 0 |
| Telekomunikasi | TLKM | 0 |
| Konsumsi | UNVR, ICBP, INDF, KLBF, GGRM | 0 |
| Industri | ASII, SMGR | 0 |
| Energi dan Tambang | ADRO, PTBA, INCO, MEDC, ITMG | 1 |

Emiten energi dan tambang diberi nilai 1 karena menjual komoditas yang harganya sering bereaksi terhadap ketegangan geopolitik. Emiten lain bergantung pada ekonomi domestik sehingga diberi nilai 0. Seluruh emiten sudah tercatat sebelum 2011 supaya panelnya seimbang.

<br/>

## **Alur Analisis**

Notebook disusun berurutan dengan detail sebagai berikut.

| Tahap | Inti pembahasan | Keputusan penting |
| --- | --- | --- |
| *Introduction* | Latar belakang dan hipotesis beserta keterangan variabel | GPR Indonesia menjadi sentimen utama dan GPR global hanya pembanding |
| *Data Cleansing* | Duplikasi dan *missing value* pada data GPR dan harga saham | Sel kosong GPR tidak diisi karena indeks memang belum diukur sebelum 1985. Hari kosong pada harga tidak disalin dari hari lain agar tidak muncul return nol buatan |
| *Exploratory Data Analysis* | Pola sentimen dan return | Sentimen berautokorelasi negatif dan memiliki *fat tail*. Hubungan awal dengan return portofolio nyaris nol |
| Uji Asumsi | Pemilihan model panel lalu delapan pemeriksaan asumsi | CEM terpilih. Pelanggaran ditangani lewat *standard error* yang dikelompokkan per bulan |
| *Modelling* | H1 sampai H4 | Regresi OLS pada panel gabungan. Pembandingnya HC3 dan *cluster* per emiten serta Driscoll-Kraay |
| Uji *Robustness* | Delapan spesifikasi termasuk *baseline* | Arah dan besar koefisien dibandingkan antar spesifikasi |
| Kesimpulan | Ringkasan hipotesis dan interpretasi ekonomi beserta keterbatasan | Hasil dibaca sebagai asosiasi dan bukan kausalitas |

Sentimen dibentuk dari selisih biasa GPR Indonesia dan bukan selisih log. Alasannya, indeks bernilai nol pada 6 bulan sehingga logaritmanya tidak terdefinisi. Sentimen pembanding dari GPR global memakai selisih log karena indeksnya tidak pernah nol.

<br/>

## **Hasil Uji Asumsi**

Berikut adalah ringkasan pemeriksaan asumsi beserta cara penanganannya.

| Asumsi | Uji | Hasil | Penanganan |
| --- | --- | --- | --- |
| Pemilihan model panel | Chow dan Breusch-Pagan LM | CEM tidak ditolak pada keempat model | Regresi pada panel gabungan |
| Stasioneritas | ADF dan KPSS | Level GPR Indonesia tidak stasioner sedangkan *spike* dan return stasioner | Sentimen memakai *spike* |
| Normalitas residual | Shapiro-Wilk | Tidak terpenuhi pada seluruh model | Mengandalkan sampel besar dan pemeriksaan ulang pada *robustness* |
| Homoskedastisitas | Breusch-Pagan dan White | Tidak terpenuhi pada H3 dan H4 | *Standard error* cluster per bulan |
| Spesifikasi model | RESET | Tidak terpenuhi pada H3 | Koefisien dibaca sebagai asosiasi |
| Multikolinearitas | VIF | Tidak ada masalah pada H3 dan H4 | Tidak diperlukan |
| Autokorelasi | Durbin-Watson dan Breusch-Godfrey serta Ljung-Box | Tidak terpenuhi pada H3 | *Standard error* cluster per bulan dan Driscoll-Kraay |
| Efek ARCH | ARCH | Tidak ditemukan | Tidak diperlukan |
| Independensi antar emiten | Pesaran CD | Tidak terpenuhi pada seluruh model | *Standard error* cluster per bulan |

Ketergantungan antar emiten pada bulan yang sama menjadi pelanggaran yang paling berpengaruh. Return emiten bergerak bersama sehingga *standard error* OLS biasa terlalu kecil dan uji-t dapat menyatakan hasil signifikan padahal sebenarnya tidak.

<br/>

## **Hasil Utama**

Berikut adalah hasil pada taraf signifikansi 5% dengan *standard error* yang dikelompokkan per bulan.

| Hipotesis | Koefisien utama | Nilai p | Keputusan | Temuan pendukung |
| --- | --- | --- | --- | --- |
| H1 | −0.0206 | 0.5285 (satu arah) | Tidak didukung | Kelima jenis *standard error* menghasilkan nilai p antara 0.5285 dan 0.5891 |
| H2 | 0.2144 | 0.4204 | Tidak didukung | Autokorelasi negatif sentimen tidak membentuk koefisien ini secara mekanis |
| H3 | 0.2118 | 0.3019 | Tidak didukung | Return pasar sangat signifikan (0.9443) tetapi sentimen tidak memberi tambahan |
| H4 | 0.3659 (interaksi komoditas) | 0.4118 (interaksi komoditas) dan 0.3262 (uji Wald antar emiten) | Tidak didukung | Tidak satu pun emiten signifikan setelah koreksi Holm |

Koefisien dibaca dalam % return bulanan untuk kenaikan sentimen sebesar satu standar deviasi. Seluruh koefisien setara paling banyak 3.75% dari standar deviasi return bulanan sebesar 9.7533 sehingga ukuran efeknya kecil.

November 2022 menjadi contoh yang jelas. Skor sentimen bulan itu sebesar −6.67 yang merupakan bulan terburuk. Return portofolio hanya −0.72% dan IHSG −0.25%. Desember 2022 memiliki skor terbaik (5.76) tetapi return portofolio justru turun 4.5%.

Uji *robustness* memperkuat gambaran tersebut dengan temuan sebagai berikut.

- Hanya 3 dari 32 koefisien yang signifikan. Ketiganya berasal dari pemisahan sub-periode dan tandanya berbalik antar sub-periode.
- Return sederhana dan winsorisasi hanya sedikit mengubah koefisien. Hal yang sama berlaku ketika tahun 2020 dibuang.
- Pembuangan empat bulan ekstrem membuat koefisien H2 hampir nol (0.0014) sehingga hasil baseline cukup sensitif terhadap beberapa bulan.
- Sentimen GPR global memberi koefisien H1 positif (0.5671) dengan nilai p satu arah 0.0716 yang belum melewati batas 5%.

Gagal menolak $H_0$ bukan bukti bahwa hubungannya nol. *Confidence interval* 95% untuk H1 berada pada −0.5873 sampai 0.5462. Data 190 bulan ini hanya menyatakan bahwa hubungannya belum dapat dibedakan dari nol.

<br/>

## **Keterbatasan**

Berikut adalah keterbatasan utama yang perlu diperhatikan saat membaca hasil.

- Sentimen hanyalah *proxy* karena GPR menghitung frekuensi artikel dan bukan skor sentimen dari teks berita. Akibatnya ada *error* pengukuran yang cenderung melemahkan koefisien ke arah nol.
- Sentimen bernilai sama untuk seluruh emiten pada satu bulan. Pengaruh berita spesifik perusahaan tidak dapat diuji.
- Agregasi bulanan menyembunyikan reaksi pasar yang selesai dalam hitungan jam atau hari.
- Sampel hanya memuat 17 emiten besar yang bertahan sepanjang periode sehingga ada bias penyintas.
- Indeks GPR Indonesia berskala kecil dengan *excess kurtosis* sentimen sebesar 17.14. Hasil mudah dipengaruhi beberapa bulan ekstrem seperti November 2022.
- Hubungan tidak stabil antar periode sehingga koefisien gabungan bisa menyembunyikan perubahan arah.
- Regresi pada data observasional hanya menunjukkan asosiasi. Faktor lain seperti harga minyak dan selera risiko global tidak dikontrol.

<br/>

## **Struktur Repositori**

Berikut adalah susunan file pada repositori ini.

```text
.
├── Analisis Sentimen Berita dan Return Saham Emiten Indonesia.ipynb
├── Dataset
│   ├── data_gpr_export.xls
│   ├── data_yfinance.csv
│   └── panel_sentiment_return.csv
└── README.md
```

<br/>

## **Cara Menjalankan**

Langkah menjalankan notebook adalah sebagai berikut.

1. Pasang *library* yang dibutuhkan.

   ```bash
   pip install numpy pandas yfinance matplotlib seaborn scipy statsmodels xlrd jupyter
   ```

2. Salin ketiga file pada folder `Dataset` ke folder yang sama dengan notebook. Notebook membaca file lewat nama saja sehingga letaknya harus sejajar.
3. Buka notebook di Jupyter atau VS Code lalu jalankan seluruh sel dari atas.

Koneksi internet hanya dibutuhkan bila `data_yfinance.csv` tidak ada. Pada kondisi itu harga diunduh dari Yahoo Finance lalu disimpan sebagai *cache*. Biarkan file tersebut tetap ada supaya hasilnya sama dengan yang dilaporkan di sini.

<br/>

## **Sumber Data dan Rujukan**

Data sentimen berasal dari indeks GPR yang dapat diunduh pada [halaman resmi GPR](https://www.matteoiacoviello.com/gpr.htm). Harga saham diambil dari Yahoo Finance lewat *library* `yfinance`. Metode indeksnya dijelaskan pada makalah berikut.

> D. Caldara dan M. Iacoviello, "Measuring geopolitical risk," *American Economic Review*, vol. 112, no. 4, pp. 1194-1225, 2022, doi: [10.1257/aer.20191823](https://doi.org/10.1257/aer.20191823).

Daftar rujukan lengkap dengan format IEEE tersedia pada bagian Daftar Pustaka di akhir notebook.
