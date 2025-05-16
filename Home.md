**📌 Home**

Selamat datang di repositori proyek prediksi Status BMI menggunakan Machine Learning!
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

Load Data


Membaca file Excel train_data.xlsx dan test_data.xlsx
Menangani error jika file tidak ditemukan
Preprocessing
Menangani missing value
Encoding fitur kategorikal
Standarisasi fitur numerikal menggunakan pipeline
Menggunakan ColumnTransformer untuk preprocessing campuran
Modeling & Evaluasi
Menggunakan 3 model: Naive Bayes, Decision Tree, dan XGBoost
Evaluasi dengan 10-Fold Cross Validation
Pemilihan model berdasarkan rata-rata akurasi tertinggi
Prediksi & Output
Melatih model terbaik dengan seluruh data latih
Melakukan prediksi pada data uji
Menyimpan hasil ke dalam dua file .csv

