[English](README.md) | **Bahasa Indonesia**

# Superstore Sales Analysis

Proyek data penjualan retail yang membandingkan dua cara bekerja dengan data yang sama: analisis deskriptif ala Data Analyst (exploratory data analysis, atau EDA) dan pemodelan prediktif ala Data Science (klasifikasi Decision Tree). Semuanya dikerjakan dalam satu Jupyter Notebook dengan Python.

Dataset yang dipakai adalah [Superstore Sales Dataset](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting) dari Kaggle: 9.800 transaksi retail global dengan informasi pelanggan, produk, lokasi, dan penjualan. Proyek ini merupakan latihan untuk memahami perbedaan kedua pendekatan tersebut.

## Tangkapan layar

<p align="center">
  <img src="docs/screenshots/superstore-sales-analysis-1.webp" width="100%" alt="Superstore Sales Analysis" />
</p>
<p align="center">
  <img src="docs/screenshots/superstore-sales-analysis-2.webp" width="49%" alt="Superstore Sales Analysis" />
  <img src="docs/screenshots/superstore-sales-analysis-3.webp" width="49%" alt="Superstore Sales Analysis" />
</p>

## Isi notebook

1. **Exploratory data analysis.** Memeriksa bentuk dan kolom data, merangkum data, menampilkan distribusi Sales, dan membandingkan total penjualan per kategori produk dan per region.
2. **Klasifikasi Decision Tree.** Setiap transaksi diberi label High jika Sales-nya di atas median dan Low jika tidak. Region, Category, dan Segment di-label-encode sebagai fitur, data dibagi 80% untuk pelatihan dan 20% untuk pengujian, lalu Decision Tree (`max_depth=4`, `random_state=42`) dilatih dan dievaluasi. Feature importance menunjukkan masukan mana yang paling berpengaruh.

## Temuan utama

- Distribusi Sales condong ke kanan (right-skewed): sebagian besar transaksi bernilai kecil, dengan beberapa transaksi besar hingga $22.638 yang menarik rata-rata ($230,77) jauh di atas median ($54,49).
- Technology adalah kategori dengan penjualan tertinggi ($827.456), diikuti Furniture ($728.659) dan Office Supplies ($705.422).
- Region West memiliki penjualan tertinggi ($710.220) dan South terendah ($389.151), sekitar 45% lebih rendah dari West.
- Decision Tree mencapai akurasi 69,18% dengan tiga fitur sederhana. Category menjadi faktor yang sangat dominan (98,5% dari importance), jauh di atas Region (1,1%) dan Segment (0,4%).

## Teknologi

- Python
- Pandas untuk manipulasi dan agregasi data
- Matplotlib dan Seaborn untuk grafik
- Scikit-learn untuk label encoding, pembagian data latih dan uji, klasifikasi Decision Tree, dan evaluasi
- Jupyter Notebook

## Struktur proyek

```
superstore-sales-analysis/
├── train.csv                  # dataset mentah (9.800 baris, 18 kolom)
├── analisis_penjualan.ipynb   # notebook analisis lengkap
└── docs/screenshots/          # gambar yang dipakai di README ini
```

## Memulai

```bash
git clone https://github.com/dimxdev/superstore-sales-analysis.git
cd superstore-sales-analysis
pip install pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook analisis_penjualan.ipynb
```

Notebook juga dapat dibuka di VS Code. Jalankan sel secara berurutan dari atas ke bawah. Notebook membaca `train.csv` dari folder yang sama, jadi jalankan dari direktori utama repositori.

## Konteks

Proyek belajar pribadi, dibuat sebagai bagian dari transisi dari latar belakang Software Engineering menuju Data Analyst. Komentar di dalam notebook ditulis dalam bahasa Indonesia.
