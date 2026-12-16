# Prediksi Keterlambatan Pengiriman dan Analisis Skor Ulasan Pelanggan Olist

# Prediksi Keterlambatan Pengiriman dan Analisis Skor Ulasan Pelanggan Olist

Proyek Data Science · Kelompok Apa (56)

| NIM | Nama | Kelas Praktikum | Kelas Teori |
| --- | --- | --- | --- |
| 123240074 | Selgy Pradista Risqi | IF-I | IF-E |
| 123240082 | Muhammad Zidane Zulfikar | IF-C | IF-E |
| 123240099 | Asiil Nasywa Rabbani | IF-G | IF-E |
| 123240229 | Riesky Tanto Firmansyah | IF-F | IF-E |

Proyek ini menganalisis hubungan ketepatan pengiriman dengan skor ulasan pelanggan dan memprediksi risiko keterlambatan pesanan di marketplace Olist menggunakan kerangka CRISP-DM.

[Buka notebook analisis](olist_crisp_dm_2.ipynb)

## Langkah Running Program

1. Clone repository:

   ```bash
   git clone https://github.com/cipluk4n/DataScience_Kelompok-apa.git
   cd DataScience_Kelompok-apa
   ```

2. Unduh [dataset Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) dan tempatkan file CSV pada folder `dataset/`.

3. Instal library yang diperlukan:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
   ```

4. Buka notebook:

   ```bash
   jupyter notebook olist_crisp_dm_2.ipynb
   ```

5. Jalankan seluruh cell secara berurutan menggunakan fitur Run All.

Notebook juga dapat dijalankan menggunakan VS Code atau Google Colab dengan menyesuaikan lokasi dataset.

## Langkah Running Program
1. Clone repository:
    ```
    git clone https://github.com/cipluk4n/DataScience_Kelompok-apa
    ```
2. Buka file olist_crisp_dm_2.ipynb:
    ```
    code olist_crisp_dm_2.ipynb
    ```  

## Business Understanding

Pengelola marketplace, tim operasional, dan mitra logistik dapat memakai hasil analisis untuk memahami pengalaman pelanggan dan memprioritaskan peninjauan pesanan berisiko. Proyek menjawab dua pertanyaan.

1. Bagaimana perbedaan skor ulasan antara pesanan yang tiba tepat waktu dan pesanan yang terlambat? Skor 1–5 digunakan sebagai indikator kepuasan pelanggan.
2. Setelah pesanan disetujui dan tenggat penjual tersedia, seberapa baik Random Forest dan XGBoost dapat mendeteksi pesanan yang akan terlambat?

Satu observasi mewakili satu pesanan. Pesanan diberi label terlambat (`is_late = 1`) jika tanggal tiba melewati tanggal estimasi. Pesanan yang tiba pada atau sebelum tanggal estimasi diberi label tepat waktu (`is_late = 0`).

Kriteria keberhasilan model adalah **F1 kelas terlambat pada data uji yang lebih tinggi daripada baseline kelas mayoritas**. Precision, recall, accuracy, dan confusion matrix melengkapi evaluasi agar kesalahan pada kelas minoritas terlihat.

## Data Understanding

Dataset publik Olist mencakup 99.441 pesanan dari Brasil pada periode 2016–2018. Notebook memeriksa kualitas data dan memakai enam tabel CSV berikut.

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

| File | Peran |
| --- | --- |
| `olist_orders_dataset.csv` | Status pesanan, waktu pembelian dan persetujuan, serta tanggal estimasi dan penerimaan aktual |
| `olist_order_reviews_dataset.csv` | Skor ulasan yang dirata-ratakan per pesanan sebelum dibandingkan antarstatus pengiriman |
| `olist_order_items_dataset.csv` | Tenggat pengiriman tiap item dan identitas penjual untuk membentuk rute per pesanan |
| `olist_customers_dataset.csv` | Negara bagian tujuan dan awalan kode pos pelanggan |
| `olist_sellers_dataset.csv` | Negara bagian asal dan awalan kode pos penjual |
| `olist_geolocation_dataset.csv` | Koordinat untuk memperkirakan lokasi berdasarkan awalan kode pos |

Eksplorasi dimulai dari distribusi status pesanan. Dari 96.478 pesanan berstatus `delivered`, sebanyak 96.470 memiliki tanggal yang diperlukan untuk membandingkan durasi estimasi dan aktual. Sebanyak **6.534 pesanan (6,77%)** tiba terlambat. Notebook kemudian melihat sebaran jumlah hari keterlambatan dan membandingkan skor ulasan.

| Status Pengiriman | Jumlah Pesanan dengan Ulasan | Rata-rata Skor | Median |
| --- | ---: | ---: | ---: |
| Tepat waktu | 89.443 | 4,29 | 5 |
| Terlambat | 6.381 | 2,27 | 1 |

Pesanan yang tiba tepat waktu memiliki rata-rata skor ulasan sebesar **4,29**, sedangkan pesanan terlambat sebesar **2,27**. Selisih sebesar 2,02 poin menunjukkan adanya hubungan antara ketepatan pengiriman dan skor ulasan pelanggan pada data Olist.

## Data Preparation dan Modeling

Notebook menyiapkan data pemodelan melalui beberapa tahapan pembersihan dan rekayasa fitur.

| Tahapan | Jumlah Pesanan |
| --- | ---: |
| Seluruh pesanan | 99.441 |
| Pesanan berstatus delivered | 96.478 |
| Tanggal untuk EDA lengkap | 96.470 |
| Informasi waktu untuk pemodelan lengkap | 96.456 |
| Setelah penghapusan outlier ekstrem | 96.455 |
| Setelah penghapusan data tanpa informasi jarak | 95.978 |

Satu pesanan dengan nilai `seller_deadline_gap` sebesar 1.052 hari dikeluarkan dari data pemodelan karena memiliki nilai ekstrem. Setelah penghapusan, nilai maksimum fitur tersebut menjadi 97 hari.

Data geolocation disaring menggunakan rentang latitude -34 hingga 6 dan longitude -74 hingga -32. Sebanyak 31 catatan koordinat berada di luar batas tersebut dan dikeluarkan. Koordinat kemudian diagregasi menggunakan median berdasarkan awalan kode pos sehingga menghasilkan 19.011 pasangan koordinat.

Jarak antara pelanggan dan penjual dihitung menggunakan metode Haversine dengan mengambil jarak maksimum per pesanan. Sebanyak 477 pesanan tanpa hasil perhitungan jarak dikeluarkan sehingga diperoleh **95.978 pesanan** untuk pemodelan.

Fitur model dihitung berdasarkan informasi yang tersedia sebelum barang tiba.

| Fitur | Definisi | Alasan Pemilihan |
| --- | --- | --- |
| `estimated_delivery_days` | Hari penuh dari pembelian hingga estimasi penerimaan | Merepresentasikan waktu yang tersedia untuk memenuhi estimasi |
| `approval_time` | Durasi dari pembelian hingga persetujuan dalam jam | Merepresentasikan waktu yang digunakan pada tahap persetujuan |
| `seller_deadline_gap` | Hari penuh dari pembelian hingga tenggat pengiriman paling awal di antara item pesanan | Merepresentasikan alokasi waktu bagi penjual untuk memproses pengiriman |
| `distance_per_day` | Jarak maksimum per pesanan dibagi estimated_delivery_days, dalam km/hari | Merepresentasikan tuntutan kecepatan pengiriman relatif terhadap estimasi |
| `is_interstate` | 1 jika minimal satu penjual berada di negara bagian berbeda dari pelanggan; 0 jika tidak | Merepresentasikan perbedaan wilayah administratif pengiriman |

Hasil analisis fitur menunjukkan bahwa tingkat keterlambatan meningkat dari 4,00% pada kelompok distance_per_day 0–10 km/hari menjadi 21,34% pada kelompok di atas 100 km/hari. Pengiriman antar-state juga memiliki tingkat keterlambatan sebesar 8,02%, sedangkan pengiriman dalam state yang sama sebesar 4,51%.

Tanggal tiba aktual digunakan untuk membentuk label, sedangkan skor ulasan digunakan untuk analisis deskriptif. Kelima fitur akhir tidak memiliki missing value maupun infinite value.

Data dibagi secara acak menjadi 80% data latih (76.782 pesanan) dan 20% data uji (19.196 pesanan) dengan `random_state=42`.

Random Forest menggunakan `class_weight="balanced"`, sedangkan XGBoost menggunakan `scale_pos_weight` berdasarkan rasio kelas pada data latih untuk menangani ketidakseimbangan kelas.

Pemilihan parameter menggunakan GridSearchCV dengan validasi silang tiga fold pada data latih dan F1-score kelas terlambat sebagai metrik utama.

| Model | Parameter Terbaik | F1 Validasi |
| --- | --- | ---: |
| Random Forest | max_depth=8, min_samples_leaf=20 | 0,187 |
| XGBoost | max_depth=5, learning_rate=0.1 | 0,192 |

Kedua model menggunakan 100 pohon.

## Evaluation

### Hasil Training

| Model | F1 Terlambat | Precision Terlambat | Recall Terlambat | Accuracy |
| --- | ---: | ---: | ---: | ---: |
| Baseline kelas mayoritas | 0,000 | 0,0% | 0,0% | 93,2% |
| Random Forest | 0,203 | 11,9% | 68,8% | 63,4% |
| XGBoost | 0,214 | 12,6% | 69,9% | 65,2% |

### Hasil Testing

| Model | F1 Terlambat | Precision Terlambat | Recall Terlambat | Accuracy |
| --- | ---: | ---: | ---: | ---: |
| Baseline kelas mayoritas | 0,000 | 0,0% | 0,0% | 93,3% |
| Random Forest | 0,178 | 10,4% | 60,7% | 62,6% |
| XGBoost | 0,183 | 10,8% | 60,6% | 63,9% |

XGBoost memperoleh F1-score, precision, dan accuracy yang lebih tinggi dibandingkan Random Forest. Pada ambang prediksi bawaan, sekitar 11 dari 100 peringatan XGBoost benar, dan model berhasil mendeteksi sekitar 61 dari 100 pesanan yang benar-benar terlambat. Sementara itu, Random Forest memiliki recall yang sedikit lebih tinggi sebesar 60,7%, tetapi menghasilkan proporsi peringatan yang salah lebih besar.

Berdasarkan F1-score kelas terlambat sebagai metrik evaluasi utama, **XGBoost menjadi model terbaik dengan F1-score sebesar 0,183**.

Kedua model menunjukkan indikasi overfitting, dengan selisih F1-score antara data latih dan data uji sebesar 0,025 pada Random Forest dan 0,031 pada XGBoost. Learning curve menunjukkan bahwa selisih performa cenderung mengecil seiring bertambahnya jumlah data latih, tetapi performa validasi masih relatif stagnan.

Meskipun kedua model berhasil melampaui baseline berdasarkan F1-score kelas terlambat, precision yang masih rendah menunjukkan bahwa model belum mampu membedakan pesanan terlambat dan tepat waktu secara optimal. Oleh karena itu, hasil prediksi lebih sesuai digunakan sebagai pendukung peninjauan pesanan berisiko daripada sebagai dasar pengiriman notifikasi otomatis kepada pelanggan.

Pengembangan selanjutnya dapat dilakukan melalui penambahan fitur yang lebih representatif, threshold tuning, dan validasi menggunakan data yang lebih baru untuk meningkatkan performa model sesuai kebutuhan operasional.

