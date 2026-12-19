# Customer Personality Analysis

Final Project Unsupervised Machine Learning — S1 Sains Data ITS, Gasal 2026/2027.

## Luaran proyek

- [Notebook analisis](Unsupervised_Revisi.ipynb)
- [Infografis final (PDF)](Infografis_Kelompok9.pdf)
- [Dataset](marketing_campaign.csv)
- [Visualisasi](figures/)

## Tujuan

Proyek ini bertujuan mengidentifikasi kelompok pelanggan ritel berdasarkan karakteristik ekonomi dan perilaku belanja menggunakan pendekatan unsupervised learning. Unit observasi adalah satu pelanggan.

Pertanyaan analisis utama: **Bagaimana segmentasi pelanggan dapat membantu memahami karakteristik pelanggan, dan apakah clustering memberikan nilai tambah dibandingkan aturan sederhana dalam memilih target kampanye?**

## Metodologi

1. **Persiapan data:** dari 2.240 pelanggan, empat outlier dikeluarkan sehingga tersisa 2.236 observasi. Nilai Income yang hilang ditangani dengan imputasi median.
2. **Rekayasa fitur:** membentuk TotalSpent dan proporsi belanja atau kanal pembelian. Pendekatan ekonomi menggunakan Income, Age, TotalSpent, NumDealsPurchases, NumWebVisitsMonth, dan WineShare. Pendekatan perilaku digunakan sebagai pembanding.
3. **Clustering:** fitur distandardisasi menggunakan StandardScaler. K-Means mengelompokkan pelanggan berdasarkan jarak terhadap centroid, sedangkan Agglomerative Hierarchical Clustering (Ward) menggabungkan kelompok dengan meminimalkan kenaikan variasi dalam cluster.
4. **Evaluasi:** kandidat k=2–10 diperiksa menggunakan Silhouette (lebih tinggi lebih baik), Calinski–Harabasz (lebih tinggi lebih baik), Davies–Bouldin (lebih rendah lebih baik), dan batas ukuran cluster minimal 5%. Stabilitas diperiksa menggunakan Adjusted Rand Index (ARI) pada 30 subsampel berukuran 80%.
5. **Interpretasi dan targeting:** profil cluster diperiksa dalam satuan asli, kemudian respons kampanye historis dibandingkan dengan aturan ranking Income dan TotalSpent pada jumlah target yang sama.

## Hasil dan pembahasan

K-Means k=3 dipilih berdasarkan gabungan kualitas pemisahan, stabilitas, ukuran kelompok, dan interpretabilitas bisnis, bukan semata-mata skor tertinggi.

| Indikator | Hasil |
| --- | ---: |
| Silhouette | 0,280 |
| Calinski–Harabasz | 928,6 |
| Davies–Bouldin | 1,324 |
| Rata-rata ARI K-Means | 0,974 |
| Rata-rata ARI Ward | 0,492 |

| Segmen | Jumlah | Proporsi pelanggan | Kontribusi belanja | Respons kampanye |
| --- | ---: | ---: | ---: | ---: |
| Low Spenders | 706 | 31,6% | 5,51% | 10,91% |
| Mid Spenders | 830 | 37,1% | 29,10% | 11,33% |
| High Spenders | 700 | 31,3% | 65,39% | 23,29% |

High Spenders memiliki kontribusi pengeluaran dan respons kampanye tertinggi di antara ketiga segmen. Namun, hal tersebut belum membuktikan bahwa clustering merupakan strategi targeting terbaik.

### Perbandingan strategi targeting

| Strategi | Jumlah target | Respons historis |
| --- | ---: | ---: |
| K-Means High Spenders | 700 | 23,29% |
| Top 700 Income | 700 | 23,71% |
| Top 700 TotalSpent | 700 | 25,43% |

Rata-rata respons seluruh pelanggan adalah 14,9%. Ranking TotalSpent menghasilkan respons historis 2,14 poin persentase lebih tinggi daripada K-Means High Spenders.

## Rekomendasi dan keterbatasan

Gunakan clustering untuk memahami profil pelanggan dan merancang pesan pemasaran yang sesuai dengan masing-masing segmen. Untuk pemilihan target kampanye secara langsung, ranking TotalSpent merupakan alternatif sederhana yang layak diuji.

Silhouette 0,280 menunjukkan pemisahan cluster masih terbatas. Hasil juga sensitif terhadap pilihan scaling (ARI StandardScaler vs RobustScaler sebesar 0,522). Perbandingan respons bersifat deskriptif historis, bukan bukti kausal atau jaminan performa masa depan. Lakukan validasi pada data baru dan A/B testing sebelum penerapan kampanye.

## Sumber data
[Customer Personality Analysis — Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis).
## Penggunaan AI

| Alat | Tujuan dan bagian yang dibantu |
| --- | --- |
| ChatGPT | Analisis awal dan perencanaan pembuatan infografis. |
| Claude | Referensi kode akhir dan pembuatan visualisasi. |

**Verifikasi oleh tim:** Pengecekan kualitas infografis akhir. Verifikasi kode dan visualisasi perlu dikonfirmasi oleh tim.

## Anggota dan kontribusi

| Nama | NRP | Kontribusi |
| --- | --- | --- |
| Constantine Calvin Gosal Jo | 5052241010 | Membuat konsep kode awal, menentukan metrik evaluasi, menyusun infografis, dan membuat repositori GitHub. |
| Marvelio Jonathan Wijaya | 5052241017 | Menyusun dan merapikan kode akhir, membuat konsep isi infografis, menyusun infografis, serta mempersiapkan file untuk di-push ke GitHub. |
| Yafi Muhammad Faldin | 5052241026 | Membuat konsep kode awal, menentukan metode clustering, membuat konsep desain infografis, dan menyusun infografis. |

## Menjalankan analisis

Jalankan dari folder utama repositori. Dataset menggunakan file `marketing_campaign.csv` yang tersedia di root.

```bash
git clone https://github.com/Constantine1507/Unsupervised-ML-.git
cd Unsupervised-ML-
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name usml-kelompok9
```

Buka notebook dengan Jupyter atau VS Code yang mendukung notebook, pilih kernel usml-kelompok9, lalu Restart & Run All. Grafik yang sudah dipublikasikan tersedia di figures/. Notebook dapat menghasilkan ulang grafik sesuai kode yang dijalankan. Versi Python dan kompatibilitas dependensi perlu dikonfirmasi melalui eksekusi bersih; belum ada klaim bahwa pengujian tersebut telah selesai.

## Struktur repositori

```text
.
├── README.md
├── .gitignore
├── requirements.txt
├── Unsupervised_Revisi.ipynb
├── marketing_campaign.csv
├── Infografis_Kelompok9.pdf
└── figures/ (14 visualisasi)
```

## Visualisasi utama

### Evaluasi clustering

![Metrik terhadap k](figures/04_metrik_vs_k.png)

![Stabilitas ARI](figures/07_stabilitas_ari.png)

### Profil pelanggan

![Profil cluster](figures/11_profil_heatmap.png)

### Evaluasi targeting

![Perbandingan strategi](figures/14_respons_strategi.png)

## Pemeriksaan reproduksi

Setelah menjalankan notebook, cocokkan jumlah observasi, ukuran cluster, Silhouette, ARI, dan respons kampanye dengan tabel hasil di atas serta infografis. Catat versi Python dan library aktual dengan `python --version` dan `python -m pip freeze`. Jangan menyatakan hasil terverifikasi sebelum pemeriksaan selesai.
