**📌 Home**``

Selamat datang di repositori proyek prediksi Status BMI menggunakan Machine Learning!``
Proyek ini menggunakan beberapa model klasifikasi seperti Naive Bayes, Decision Tree, dan XGBoost untuk memprediksi status BMI berdasarkan data input.

➡️ Lihat halaman [📊 Model & Evaluasi](https://github.com/sabrinasalva-dev/Implemtasi-Machine-Learning-dan-membandingkan-metode-XGB-DecisionTree-dan-Naive-Bayes./wiki/_new#model--evaluasi) untuk detail perbandingan performa model.

➡️ Lihat halaman [📁 Struktur Folder](https://github.com/sabrinasalva-dev/Implemtasi-Machine-Learning-dan-membandingkan-metode-XGB-DecisionTree-dan-Naive-Bayes./wiki/_new#struktur-folder) untuk mengetahui struktur file proyek.

➡️ Cek [📤 Hasil & Output](https://github.com/sabrinasalva-dev/Implemtasi-Machine-Learning-dan-membandingkan-metode-XGB-DecisionTree-dan-Naive-Bayes./wiki/_new#hasil--output) untuk melihat file output akhir.

**🔍 Deskripsi Proyek**

Proyek ini bertujuan untuk membangun model klasifikasi yang dapat memprediksi status BMI (Body Mass Index) seseorang berdasarkan beberapa fitur input.

Teknologi yang Digunakan:

Python

Scikit-learn

XGBoost

Pandas

NumPy

Pipeline & ColumnTransformer


📂 Struktur Folder

📁 project/

│
├── train_data.xlsx              # Dataset untuk training

├── test_data.xlsx               # Dataset untuk prediksi

├── hasil_prediksi.csv           # Output hasil prediksi (Y saja)

├── hasil_prediksi_lengkap.csv   # Output prediksi + data asli

├── main.py                      # Script utama proyek

└── README.md                    # Dokumentasi umum


⚙️ Alur Proyek

1. Load Data

   * Membaca file Excel train_data.xlsx dan test_data.xlsx

   * Menangani error jika file tidak ditemukan

2. Preprocessing

   * Menangani missing value

   * Encoding fitur kategorikal

   * Standarisasi fitur numerikal menggunakan pipeline

   * Menggunakan ColumnTransformer untuk preprocessing campuran 

3. Modeling & Evaluasi

   * Menggunakan 3 model: Naive Bayes, Decision Tree, dan XGBoost Evaluasi dengan 10-Fold Cross Validation

   * Pemilihan model berdasarkan rata-rata akurasi tertinggi Prediksi & Output

   * Melatih model terbaik dengan seluruh data latih

   * Melakukan prediksi pada data uji

   * Menyimpan hasil ke dalam dua file .csv

```
# Evaluasi semua model
accuracy_nb = evaluate_model(pipeline_nb, X_train, y, "Naive Bayes")

accuracy_dt = evaluate_model(pipeline_dt, X_train, y, "Decision Tree")

accuracy_xgb = evaluate_model(pipeline_xgb, X_train, y, "XGBoost")

```
<img width="429" alt="Screenshot 2025-05-16 at 08 10 07" src="https://github.com/user-attachments/assets/f85d267e-faca-48be-87b3-7b73f82e9d8e" />

🔎 XGBoost dipilih sebagai model terbaik karena memiliki akurasi dan stabilitas terbaik.

📤 Hasil & Output

Setelah proses pelatihan dan prediksi selesai, dua file utama dihasilkan:

hasil_prediksi.csv — Hanya berisi hasil prediksi target (Status BMI)

hasil_prediksi_lengkap.csv — Berisi seluruh data test asli + kolom prediksi
