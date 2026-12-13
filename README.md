# KLASIFIKASI JENIS KISMIS MENGGUNAKAN ALGORITMA KNN DAN RANDOM FOREST

Klasifikasi Jenis Kismis (Raisin Classification) Menggunakan Algoritma K-Nearest Neighbors dan Random Forest

---

1.**Deskripsi Proyek**

   Proyek ini bertujuan untuk menerapkan tahapan dasar *Data Science Workflow* dalam menyelesaikan permasalahan klasifikasi biner menggunakan Raisin Dataset. Dataset ini berisi karakteristik fisik kismis yang digunakan untuk mengidentifikasi dan mengklasifikasikan dua jenis kismis, yaitu Kecimen dan Besni.

   Proses analisis dilakukan menggunakan bahasa pemrograman Python, dimulai dari pemahaman data, eksplorasi data, validasi dan pembersihan data, seleksi fitur, preprocessing, pembangunan model klasifikasi, hingga evaluasi dan perbandingan hasil klasifikasi.

   Dalam proyek ini digunakan dua algoritma klasifikasi, yaitu **K-Nearest Neighbors (KNN)** dan **Random Forest**. Kedua algoritma tersebut digunakan untuk mengetahui dan membandingkan kemampuan model dalam mengklasifikasikan jenis kismis berdasarkan karakteristik fisiknya.

2.**Tujuan Proyek**

   1. Mengetahui karakteristik fisik kismis berdasarkan variabel yang tersedia dalam Raisin Dataset.
   2. Membangun model klasifikasi KNN dan Random Forest menggunakan variabel-variabel prediktor yang tersedia untuk memprediksi jenis kismis.
   3. Mengetahui kemampuan model KNN dan Random Forest dalam mengklasifikasikan sampel kismis ke dalam kelas Kecimen dan Besni berdasarkan hasil evaluasi model.
   
3.**Dataset**

   Dataset yang digunakan dalam proyek ini adalah **Raisin Dataset** yang diperoleh dari UCI Machine Learning Repository.

   Informasi dataset:
   - Nama dataset: Raisin Dataset
   - Jumlah observasi: 900
   - Jumlah variabel independen: 7
   - Jumlah variabel dependen: 1
   - Jenis permasalahan: Klasifikasi biner
   - Variabel target: Class
   - Kategori target: Kecimen dan Besni

   **Sumber Dataset:**

   UCI Machine Learning Repository

   https://archive.ics.uci.edu/dataset/850/raisin

4.**Deskripsi Variabel**

   Dataset Raisin memiliki tujuh variabel independen yang menggambarkan karakteristik fisik kismis dan satu variabel dependen sebagai target klasifikasi.

   | Variabel | Keterangan |
   |---|---|
   | Area | Luas area kismis |
   | MajorAxisLength | Panjang sumbu utama kismis |
   | MinorAxisLength | Panjang sumbu minor kismis |
   | Eccentricity | Tingkat eksentrisitas bentuk kismis |
   | ConvexArea | Luas area convex kismis |
   | Extent | Rasio luas objek terhadap luas bounding box |
   | Perimeter | Keliling objek kismis |
   | Class | Jenis kismis, yaitu Kecimen dan Besni |

5.**Metodologi**

   Tahapan pengerjaan proyek dilakukan melalui beberapa proses berikut.

   **1. Data Understanding**

   Memahami struktur dan karakteristik dataset melalui pemeriksaan lima observasi pertama, dimensi data, tipe data, statistik deskriptif, distribusi kelas, serta visualisasi data.

   **2.  Data Validation**

   Melakukan pemeriksaan kualitas data, meliputi missing value, data duplikat, tipe data, serta kesesuaian nilai pada setiap variabel.

   **3 Data Cleaning dan Splitting data**

   Melakukan pembersihan data apabila ditemukan permasalahan seperti missing value, data duplikat, atau ketidaksesuaian data.

   **4. Feature Selection**

   Melakukan pemilihan variabel independen berdasarkan relevansi terhadap variabel target. Seleksi fitur juga mempertimbangkan korelasi antarvariabel independen untuk mengidentifikasi fitur yang memiliki hubungan sangat kuat.

   **5. Kontruksi Data**

   Melakukan persiapan data sebelum pemodelan, termasuk standardisasi fitur sesuai kebutuhan algoritma KNN dan Random Forest.

   **6. Penentuan Label Data**

   Membagi dataset menjadi data latih dan data uji dengan proporsi 80:20 menggunakan `random_state=42` dan stratifikasi kelas.

   **8. Modeling**

   Membangun dua model klasifikasi menggunakan algoritma KNN dan Random Forest.

   **9 Model Evaluation**

   Melakukan evaluasi terhadap kedua model menggunakan Accuracy, Precision, Recall, F1-Score, dan Confusion Matrix.

6.**Algoritma yang Digunakan**

   **K-Nearest Neighbors (KNN)**

   KNN merupakan algoritma klasifikasi yang menentukan kelas suatu data berdasarkan mayoritas kelas dari sejumlah tetangga terdekat. Algoritma ini digunakan karena dapat mengklasifikasikan jenis kismis berdasarkan kemiripan karakteristik fisiknya.

   **Random Forest**

   Random Forest merupakan algoritma klasifikasi berbasis ensemble learning yang menggabungkan beberapa pohon keputusan. Algoritma ini digunakan untuk mempelajari pola hubungan antara karakteristik fisik kismis dan kategori kelasnya.

7.**Struktur Repositori**

   Klasifikasi-Jenis-Kismis-KNN-Random-Forest/
│
├── README.md
│
├── dataset/
│   └── Raisin_Dataset.xlsx
│
├── notebook/
│   ├── Proyek_Klasifikasi
│   └── Project_PSD_Final.ipynb
│
├── Laporan_Project/
│   └── Laporan_PSD_Project_Kelompok D.pdf
│
├── PPT/
│   └── PPT_PSD_KELOMPOK_D_RAISIN.pdf



8.**Tools dan Library**

Proyek ini menggunakan bahasa pemrograman **Python** dengan bantuan beberapa library untuk mendukung proses pengolahan data, visualisasi, preprocessing, pemodelan, dan evaluasi klasifikasi.

Library yang digunakan meliputi:

1. **OS** – digunakan untuk mengelola direktori dan membuat folder penyimpanan hasil visualisasi.
2. **Warnings** – digunakan untuk mengatur atau menyembunyikan pesan peringatan selama proses analisis.
3. **NumPy** – digunakan untuk operasi numerik dan pengolahan array.
4. **Pandas** – digunakan untuk membaca, mengelola, dan memanipulasi dataset.
5. **Matplotlib** – digunakan untuk membuat visualisasi data.
6. **Seaborn** – digunakan untuk membuat visualisasi statistik, termasuk heatmap korelasi.
7. **Scikit-learn** – digunakan untuk proses pembagian data, imputasi, standardisasi, pemodelan, validasi silang, dan evaluasi klasifikasi.

### Instalasi Library

Untuk menginstal library yang diperlukan, jalankan perintah berikut pada Google Colab:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```
   ```

9. **Cara Menjalankan Program**

1. Pastikan Python telah terinstal pada perangkat.
2. Buka Google Colab 
3. Import dataset Raisin pada Python.
4. Import library yang diperlukan, seperti Pandas, NumPy, Matplotlib, Seaborn, dan Scikit-learn.
5. Jalankan proses pembacaan dataset dan pemeriksaan struktur data.
6. Lakukan eksplorasi data, visualisasi, validasi, dan preprocessing.
7. Lakukan seleksi fitur berdasarkan hasil analisis korelasi dan tingkat kepentingan fitur.
8. Bagi dataset menjadi data training dan data testing.
9. Bangun model klasifikasi menggunakan algoritma K-Nearest Neighbors (KNN) dan Random Forest.
10. Lakukan evaluasi terhadap kedua model menggunakan Accuracy, Precision, Recall, F1-Score, dan Confusion Matrix.
11. Bandingkan hasil evaluasi untuk menentukan model dengan performa klasifikasi yang lebih baik.

10. **Anggota Kelompok**
    
    1. Laveda Hafizah Wafa (K1D025087)
    2. Muhammad Rafif Adrianto (K1D025096)
    3. Ratna Maya Safina (K1D025101)
    4. Safira Aulia (K1D025103)
    5. Sarah Alimunnisa (K1D025104)
11. **Hasil dan Evaluasi**

    Bagian ini berisi hasil akhir analisis dan pemodelan, meliputi hasil eksplorasi dan preprocessing dataset, hasil seleksi fitur, hasil pembangunan model KNN dan Random Forest, perbandingan nilai accuracy, precision, recall, dan F1-score, hasil confusion matrix masing-masing model, serta interpretasi dan penentuan model yang lebih sesuai untuk klasifikasi jenis kismis.

12. **Kesimpulan**

    Proyek ini diharapkan dapat menghasilkan model klasifikasi yang mampu mengidentifikasi jenis kismis Kecimen dan Besni berdasarkan karakteristik fisiknya. Perbandingan algoritma KNN dan Random Forest dilakukan untuk mengetahui kemampuan masing-masing metode dalam menyelesaikan permasalahan klasifikasi biner.
