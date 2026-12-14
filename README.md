# Prediksi Keterlambatan Pengiriman dan Analisis Skor Ulasan Pelanggan Olist

Proyek Data Science · Kelompok Apa (56)

| NIM | NAMA | Kelas Praktikum | Kelas Teori |
| --- | --- | --- | --- |  
| 123240074 | Selgy Pradista Risqi | IF-I | IF-E |
| 123240082 | Muhammad Zidane Zulfikar | IF-C | IF-E |
| 123240099 | Asiil Nasywa Rabbani | IF-G | IF-E |
| 123240229 | Riesky Tanto Firmansyah | IF-F | IF-E |

Proyek ini menganalisis hubungan ketepatan pengiriman dengan skor ulasan pelanggan dan memprediksi risiko keterlambatan pesanan di marketplace Olist. Notebook utama mengikuti alur CRISP-DM dari Business Understanding hingga Evaluation. [Buka notebook analisis](olist_crisp_dm_2.ipynb)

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

Dataset publik Olist mencakup 99.441 pesanan dari Brasil pada periode 2016–2018. Notebook memeriksa kualitas data dan memakai enam tabel CSV berikut. [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

| File                              | Peran                                                                                         |
| --------------------------------- | --------------------------------------------------------------------------------------------- |
| `olist_orders_dataset.csv`        | Status pesanan, waktu pembelian dan persetujuan, serta tanggal estimasi dan penerimaan aktual |
| `olist_order_reviews_dataset.csv` | Skor ulasan yang dirata-ratakan per pesanan sebelum dibandingkan antarstatus pengiriman       |
| `olist_order_items_dataset.csv`   | Tenggat pengiriman tiap item dan identitas penjual untuk membentuk rute per pesanan                  |
| `olist_customers_dataset.csv`     | Negara bagian tujuan dan awalan kode pos pelanggan                                         |
| `olist_sellers_dataset.csv`       | Negara bagian asal dan awalan kode pos penjual                                             |
| `olist_geolocation_dataset.csv`   | Koordinat untuk memperkirakan lokasi berdasarkan awalan kode pos                                                            |

Eksplorasi dimulai dari distribusi status pesanan. Dari 96.478 pesanan berstatus `delivered`, 96.470 memiliki tanggal yang diperlukan untuk membandingkan durasi estimasi dan aktual. Sebanyak **6.534 pesanan (6,77%)** tiba terlambat. Notebook kemudian melihat sebaran jumlah hari keterlambatan dan membandingkan skor ulasan.

Di antara pesanan dengan ulasan, rata-rata skornya **4,29** untuk pesanan tepat waktu dan **2,27** untuk pesanan terlambat. Perbandingan ini menggambarkan hubungan yang teramati pada data Olist.

## Data Preparation dan Modeling

Notebook menyiapkan 96.456 pesanan dengan informasi tanggal dan tenggat yang lengkap. Fitur model dihitung berdasarkan informasi yang tersedia sebelum barang tiba.

| Fitur | Definisi | Alasan pemilihan |
| --- | --- | --- |
| `estimated_delivery_days` | Hari penuh dari pembelian hingga estimasi penerimaan | Merepresentasikan waktu yang tersedia untuk memenuhi estimasi |
| `approval_time` | Durasi dari pembelian hingga persetujuan dalam jam | Merepresentasikan waktu yang digunakan pada tahap persetujuan |
| `seller_deadline_gap` | Hari penuh dari pembelian hingga tenggat pengiriman paling awal di antara item pesanan | Merepresentasikan alokasi waktu bagi penjual untuk memproses pengiriman |
| `distance_per_day` | `distance_km / estimated_delivery_days`, dalam km/hari | Merepresentasikan tuntutan kecepatan pengiriman relatif terhadap estimasi |
| `is_interstate` | 1 jika minimal satu penjual berada di negara bagian berbeda dari pelanggan; 0 jika tidak | Merepresentasikan perbedaan wilayah administratif pengiriman |

Tanggal tiba aktual digunakan untuk membentuk label. Skor ulasan digunakan untuk analisis deskriptif. Data dibagi secara acak menjadi 80% data latih dan 20% data uji dengan `random_state=42`. Random Forest dan XGBoost memberi bobot lebih pada kelas terlambat. Pemilihan parameter menggunakan Grid Search dengan validasi silang tiga fold pada data latih.

## Evaluation

| Model                    | F1 terlambat | Precision terlambat | Recall terlambat | Accuracy |
| ------------------------ | -----------: | ------------------: | ---------------: | -------: |
| Baseline kelas mayoritas |        0,000 |                0,0% |             0,0% |    93,4% |
| Random Forest            |        0,181 |               10,5% |            64,1% |    61,8% |
| XGBoost                  |        0,188 |               11,1% |            61,6% |    65,0% |

Setelah penambahan fitur geografis dan feature selection, F1 kelas terlambat meningkat dari **0,155 menjadi 0,181** untuk Random Forest dan dari **0,155 menjadi 0,188** untuk XGBoost.

XGBoost memperoleh F1-score, precision, dan accuracy yang lebih tinggi dibandingkan Random Forest. Pada ambang prediksi bawaan, sekitar 11 dari 100 peringatan XGBoost benar, dan model berhasil mendeteksi sekitar 62 dari 100 pesanan yang benar-benar terlambat. Sementara itu, Random Forest memiliki recall lebih tinggi sebesar 64,1%, tetapi menghasilkan proporsi peringatan yang salah lebih besar.

Berdasarkan F1-score kelas terlambat sebagai metrik evaluasi utama, XGBoost menjadi kandidat model terbaik.

Kedua model menunjukkan indikasi overfitting ringan, dengan selisih F1-score antara data latih dan data uji sebesar 0,020 pada Random Forest dan 0,025 pada XGBoost.

Meskipun kedua model berhasil melampaui baseline berdasarkan F1-score kelas terlambat, precision yang masih rendah menunjukkan bahwa model belum mampu membedakan pesanan terlambat dan tepat waktu secara optimal. Oleh karena itu, hasil prediksi lebih sesuai digunakan sebagai pendukung peninjauan pesanan berisiko daripada sebagai dasar pengiriman notifikasi otomatis kepada pelanggan.
