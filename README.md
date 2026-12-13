# Superstore Sales Analysis

Eksplorasi data penjualan retail (EDA) dan prediksi kategori Sales menggunakan Decision Tree. Project ini dibuat sebagai latihan untuk membandingkan dua pendekatan analisis data: **descriptive analysis** (gaya Data Analyst) dan **predictive modeling** (gaya Data Science).

## Tampilan

<p align="center">
  <img src="docs/screenshots/superstore-sales-analysis-1.webp" width="100%" alt="Superstore Sales Analysis" />
</p>
<p align="center">
  <img src="docs/screenshots/superstore-sales-analysis-2.webp" width="49%" alt="Superstore Sales Analysis" />
  <img src="docs/screenshots/superstore-sales-analysis-3.webp" width="49%" alt="Superstore Sales Analysis" />
</p>

## Tentang Project

Dataset yang digunakan adalah [Superstore Sales Dataset](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting) dari Kaggle, berisi 9.800 transaksi retail global dengan informasi pelanggan, produk, lokasi, dan nilai penjualan.

Project ini terbagi menjadi dua bagian:

1. **Exploratory Data Analysis (EDA)** — menjawab pertanyaan deskriptif seperti distribusi penjualan, kategori produk terlaris, dan performa per region.
2. **Decision Tree Classification** — membangun model sederhana untuk memprediksi apakah sebuah transaksi termasuk kategori Sales tinggi atau rendah, berdasarkan Region, Category, dan Segment.

## Temuan Utama

**Distribusi Sales bersifat right-skewed** — mayoritas transaksi bernilai kecil (di bawah $1.000), namun terdapat sejumlah transaksi besar (hingga $22.638) yang menarik rata-rata ke atas. Rata-rata Sales per transaksi adalah $230,77, jauh di atas median $54,49.

**Technology adalah kategori dengan kontribusi penjualan tertinggi** ($827.456), diikuti Furniture ($728.659) dan Office Supplies ($705.422), dengan selisih yang relatif tipis antar kategori.

**Region West menyumbang penjualan tertinggi** ($710.220), sementara Region South tertinggal cukup jauh ($389.151) — sekitar 45% lebih rendah dibanding West.

**Model Decision Tree mencapai akurasi 69,18%** dalam memprediksi kategori Sales (tinggi/rendah) menggunakan tiga fitur sederhana. Analisis feature importance menunjukkan **Category adalah faktor paling dominan** (98,5%), jauh melampaui Region (1,1%) dan Segment (0,4%) — mengonfirmasi temuan EDA bahwa kategori produk sangat memengaruhi nilai transaksi.

## Tools & Library

- Python
- Pandas — manipulasi dan agregasi data
- Matplotlib & Seaborn — visualisasi data
- Scikit-learn — Label Encoding, train-test split, Decision Tree Classifier, evaluasi model

## Struktur Project

```
superstore-sales-analysis/
├── train.csv                  # dataset mentah
├── analisis_penjualan.ipynb   # notebook analisis lengkap
└── README.md
```

## Cara Menjalankan

1. Clone repository ini
2. Install dependencies: `pip install pandas matplotlib seaborn scikit-learn jupyter`
3. Buka `analisis_penjualan.ipynb` di Jupyter Notebook atau VS Code
4. Jalankan sel secara berurutan dari atas ke bawah

## Catatan

Project ini dibuat untuk tujuan pembelajaran, sebagai bagian dari proses transisi dari latar belakang Software Engineering menuju Data Analyst.
