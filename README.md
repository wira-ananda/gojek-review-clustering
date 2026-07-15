# Clustering Ulasan Pengguna Aplikasi Gojek Menggunakan MongoDB, PySpark, dan K-Means

## 1. Deskripsi Project

Project ini merupakan tugas Big Data yang bertujuan untuk mengelompokkan ulasan pengguna aplikasi Gojek berdasarkan isi review dan rating pengguna. Dataset yang digunakan adalah data ulasan aplikasi Gojek dari Google Play Store dengan versi aplikasi 4.0.0 sampai 4.9.3.

Pipeline utama pada project ini adalah:

1. Load dataset CSV ulasan Gojek.
2. Melakukan cleaning data awal.
3. Menyimpan dataset ke MongoDB.
4. Membaca data dari MongoDB ke PySpark.
5. Melakukan preprocessing teks review.
6. Melakukan tokenization dan stopword removal.
7. Mengubah teks menjadi fitur numerik menggunakan CountVectorizer dan IDF.
8. Melakukan clustering menggunakan algoritma K-Means.
9. Mengevaluasi hasil cluster menggunakan silhouette score.
10. Membuat visualisasi jumlah review per cluster.
11. Mengekspor hasil clustering ke file CSV.

## 2. Dataset

Nama file dataset awal:

```text
GojekAppReviewV4.0.0-V4.9.3_Cleaned.csv
```

Kolom pada dataset:

| Kolom | Keterangan |
|---|---|
| userName | Nama pengguna yang memberikan review |
| content | Isi ulasan pengguna |
| score | Rating aplikasi dari pengguna |
| at | Waktu review diberikan |
| appVersion | Versi aplikasi Gojek |

Jumlah data awal pada dataset adalah 225.002 baris. Setelah cleaning teks kosong, data yang dipakai untuk hasil clustering berjumlah 224.891 baris.

## 3. Teknologi yang Digunakan

| Kebutuhan | Teknologi |
|---|---|
| Pengolahan data awal | Pandas |
| Database | MongoDB |
| Koneksi MongoDB | PyMongo |
| Big Data Processing | PySpark |
| Machine Learning | Spark MLlib |
| Algoritma clustering | K-Means |
| Visualisasi | Matplotlib |
| Output | CSV |

## 4. Struktur File

```text
BIG_DATA_GOJEK_REVIEW_CLUSTERING.ipynb
README.md
data_training_gojek.csv
hasil_clustering_gojek.csv
ringkasan_cluster_gojek.csv
GojekAppReviewV4.0.0-V4.9.3_Cleaned.csv
```

Keterangan file:

| File | Fungsi |
|---|---|
| BIG_DATA_GOJEK_REVIEW_CLUSTERING.ipynb | Notebook utama proses Big Data dan clustering |
| README.md | Dokumentasi project |
| data_training_gojek.csv | Data hasil cleaning awal sebelum diberi cluster |
| hasil_clustering_gojek.csv | Data final yang sudah memiliki label cluster |
| ringkasan_cluster_gojek.csv | Ringkasan jumlah review, rata-rata rating, dan kata dominan per cluster |
| GojekAppReviewV4.0.0-V4.9.3_Cleaned.csv | Dataset awal |

## 5. Cara Menjalankan Project

### 5.1 Install Library

Jalankan perintah berikut di notebook atau terminal:

```bash
pip install pandas pymongo pyspark matplotlib
```

### 5.2 Jalankan MongoDB

Pastikan service MongoDB berjalan di lokal:

```text
mongodb://localhost:27017
```

Database yang digunakan:

```text
GojekReviewDB
```

Collection yang digunakan:

```text
raw_reviews
```

### 5.3 Jalankan Notebook

Buka file berikut di Jupyter Notebook atau VS Code:

```text
BIG_DATA_GOJEK_REVIEW_CLUSTERING.ipynb
```

Pastikan file dataset awal berada pada folder yang sama dengan notebook:

```text
GojekAppReviewV4.0.0-V4.9.3_Cleaned.csv
```

Lalu jalankan cell dari atas sampai bawah.

## 6. Metode

### 6.1 Cleaning Data Awal

Data dibersihkan dengan cara:

- Menghapus review kosong.
- Mengubah kolom `content` menjadi string.
- Mengubah kolom `score` menjadi integer.
- Menghapus data duplikat berdasarkan isi review, rating, dan waktu review.

### 6.2 Preprocessing Teks

Isi review diproses dengan langkah:

- Mengubah huruf menjadi lowercase.
- Menghapus URL.
- Menghapus angka dan karakter khusus.
- Menghapus spasi berlebih.
- Melakukan tokenization.
- Menghapus stopword Bahasa Indonesia dan kata umum review.

### 6.3 Feature Extraction

Teks review diubah menjadi fitur numerik menggunakan:

- CountVectorizer
- IDF
- VectorAssembler
- StandardScaler

Rating pengguna (`score`) juga digabungkan sebagai fitur tambahan agar cluster dapat membedakan review positif dan negatif dengan lebih baik.

### 6.4 Clustering

Algoritma yang digunakan adalah K-Means dengan jumlah cluster sebanyak 5.

```text
k = 5
```

## 7. Ringkasan Hasil Clustering

Berdasarkan hasil output CSV yang dibuat dari dataset, ringkasan cluster adalah sebagai berikut:

| Cluster | Jumlah Review | Rata-rata Score | Interpretasi |
|---|---:|---:|---|
| 0 | 34 | 5.00 | Review positif outlier / ucapan singkat |
| 1 | 54.142 | 1.17 | Keluhan pengguna / rating rendah |
| 2 | 145.951 | 4.79 | Review positif umum layanan Gojek |
| 3 | 12.358 | 4.90 | Review positif singkat dan kepuasan layanan |
| 4 | 12.406 | 4.94 | Review apresiasi / membantu dan bermanfaat |

Cluster terbesar adalah cluster 2, yang menunjukkan bahwa sebagian besar review pada dataset berisi penilaian positif terhadap layanan Gojek. Cluster 1 berisi review dengan rata-rata rating paling rendah, sehingga dapat diinterpretasikan sebagai kelompok keluhan pengguna.

## 8. Kesimpulan

Project ini menunjukkan bahwa ulasan pengguna aplikasi Gojek dapat dikelompokkan secara otomatis menggunakan pendekatan Big Data dan machine learning. Dengan MongoDB sebagai media penyimpanan, PySpark sebagai pemroses data, dan K-Means sebagai algoritma clustering, data review dalam jumlah besar dapat dianalisis untuk menemukan pola umum seperti review positif, review negatif, dan review apresiasi pengguna.

Hasil clustering dapat digunakan sebagai dasar untuk memahami pengalaman pengguna terhadap aplikasi Gojek, khususnya dalam mengidentifikasi kelompok review yang berisi kepuasan pengguna maupun keluhan terhadap layanan.
